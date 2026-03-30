# Guia de Implementação do Claw3D

Este documento detalha como a experiência do Claw3D foi implementada, com foco especial na interface, dinamismo, renderização 3D e física (movimentação e colisões).

O Claw3D utiliza uma arquitetura "gateway-first", onde o estado principal vive no servidor (OpenClaw) e o frontend atua como uma camada visual e interativa.

---

## 1. Renderização 3D (O Motor)

O ambiente do escritório 3D (`/office`) é construído utilizando **React Three Fiber** (uma abstração React para Three.js) e componentes utilitários do **@react-three/drei**.

### Arquitetura do Canvas
A raiz da experiência 3D reside no componente `RetroOffice3D` (`src/features/retro-office/RetroOffice3D.tsx`).
- O `<Canvas>` ocupa 100% do espaço (`absolute inset-0`).
- É usada uma câmera ortográfica (`orthographic`) para dar o estilo isométrico retro, configurada para olhar para um alvo de câmera pré-calculado.
- Os controles de câmera (`OrbitControls`) permitem que o usuário gire, mova e aplique zoom, sendo temporariamente desabilitados quando o usuário interage com ferramentas de edição de layout.
- Um controlador adaptativo de taxa de pixels (`AdaptiveDprController`) monitora o delta de quadros e ajusta dinamicamente a densidade de pixels (DPR) de renderização para garantir que a performance de quadros por segundo (FPS) se mantenha alta, mesmo em hardware mais fraco.

### Construção do Cenário e Assets
O cenário 3D é composto usando primitivas simples e componentes instanciados:
- **Chão e Paredes:** (`FloorAndWalls`) são malhas declarativas geradas no carregamento, evitando o carregamento de arquivos remotos volumosos e mantendo o carregamento rápido.
- **Móveis (Furniture):** Modelos instanciados e otimizados (`GenericFurnitureModel`, `PrimitiveInstancedWallSegmentsModel`) e interativos (`InteractiveAtmMachineModel`, `MachinePingPongTableModel`).
- As atualizações de posições são mantidas puramente via referências mutáveis durante cada quadro de animação (evitando re-renderizações React), o que é vital para não sobrecarregar o Garbage Collector do JavaScript.

---

## 2. Interface (Camada UI/UX e 2D)

O Claw3D utiliza uma abordagem de sobreposição inteligente para combinar a interface 2D padrão do Next.js/React com o Canvas 3D.

### Painéis de Interface sobre o 3D
- As barras laterais, chats, balões de diálogo de agentes e visões "imersivas" (como a tela do GitHub ou a tela do ATM) são componentes HTML/CSS padrão renderizados **em cima** do `<Canvas>`.
- A separação ocorre usando a técnica clássica de `z-index` e estilos absolutos (`absolute inset-0` ou posicionamento relativo às margens).
- Elementos como a "roster" de agentes ou notificações do servidor possuem `pointer-events-auto`, mas a maior parte da tela transparente que os segura usa `pointer-events-none`. Isso permite que o usuário consiga clicar através das áreas vazias para interagir com o chão e a câmera 3D.

### Immersive Screens
Quando um agente (ou o usuário) entra em áreas designadas como o QA Lab ou o Phone Booth, a câmera é movida usando *presets* calculados, e um modal HTML estilizado de forma a se parecer como a interface de um monitor no 3D domina o primeiro plano (`MonitorImmersiveOverlay`).

---

## 3. Dinamismo (Estados e Eventos de Tempo Real)

A parte visual do escritório não contém lógica de estado primária. As ações não são comandadas de forma imperativa ("Mova agente X para coordenada Y"); elas são **derivadas** ("Agente X está agora em estado de análise GitHub").

### Orquestração de Eventos via Gateway
- Conexões de WebSocket são realizadas pelo `GatewayClient` usando uma rotação em Node.js no servidor `Studio`.
- O cliente recebe streams e eventos brutos (como eventos de chat, execuções ou logs).
- O `gatewayRuntimeEventHandler.ts` atua como roteador, atualizando o histórico e disparando ações React (`dispatch` de Redux-like em `useAgentStore`).

### Engatilhamento de Animações
- O comportamento do escritório é processado via o interpretador `deskDirectives.ts`, que captura as intenções em linguagem natural ou estado formal.
- No `eventTriggers.ts`, os eventos são empacotados em `OfficeAnimationState`. Por exemplo, se o agente inicia um comando, o sistema cria uma "hold" que obriga a inteligência espacial a procurar a rota e alterar a animação do agente (de "idle" para "walking" e, finalmente, "working_out" ou "sitting").

---

## 4. Física, Pathfinding e Navegação

Como a performance é chave ao operar dezenas de agentes (ou até operários locais simulando a rotina) no navegador, o motor de física do Claw3D não utiliza motores pesados como Cannon.js.

### Loop de Frame Zero-React
- A navegação ocorre com a ajuda do hook interno `useAgentTick`.
- `useAgentTick` não aciona chamadas React (`useState`). Ele simplesmente muta a posição e o estado num array via referências (`renderAgentsRef.current`). A renderização do modelo (`<AgentObjectModel>`) lê essas refs dentro de um loop de `useFrame`, interpolando o movimento.

### Navegação (A* Pathfinding)
- Em vez de caminhar livremente pelos polígonos usando NavMeshes completas (que são pesadas para gerar dinamicamente), a aplicação gera um grid de navegação simples baseado no mapa do escritório (`buildNavGrid`).
- O pathfinding usa o algoritmo **A* (A-Star)** que evita blocos obstruídos pelos móveis.
- Quando o agente descobre seu alvo, o caminho (um conjunto de coordenadas 2D transformadas para mundo 3D no render) é salvo e percorrido frame a frame calculando a tangente (`Math.atan2`) para garantir a rotação correta da face do agente.

### Sistema de Colisões (Bumping)
O tratamento de colisões evita sobreposição e entrelaçamento visual na malha de navegação.
- O sistema divide o chão em "buckets" temporais (Grid Espacial de Colisão) para evitar `O(n²)` em cálculos.
- Quando a distância entre agentes (usando `Math.hypot`) diminui a menos de dois `AGENT_RADIUS`, uma força tangencial simula um empurrão visual entre ambos.
- Como pequenos "bumps" são comuns em corredores estreitos, ambos os agentes recebem uma flag de pausa rápida (`bumpedUntil`). Isso trava as pernas e interrompe a marcha simulando uma conversa breve "de corredor". O agente calcula um escape point ou reavalia sua rota.

---

## Conclusão

Implementar uma visualização espacial robusta e fluida envolve dividir rigorosamente o estado autêntico (Server/Gateway) do estado derivacional espacial (Canvas), delegando navegação e pathfinding para lógica separada de referências mutáveis que evitem lentidão em ambientes web. Com as primitivas de UI em camadas 2D misturando-se à perspectiva fixa no 3D, o resultado é performático e altamente imersivo.