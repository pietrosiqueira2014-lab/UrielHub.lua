# UrielHub v2

Universal Roblox Executor Hub — ESP, Aimbot, Fly, Gravity + Noclip, Speed, Jump, InfJump, Fullbright, NoFog, AntiAFK, CameraFOV, ClickTP, Freeze, Hitbox e Rejoin. Paleta Red/Black/White. Key system local `XJ-XXXX`.

**Languages:** [Português](#-português) | [English](#-english) | [Español](#-español)

---

## 🇧🇷 Português

### Visão Geral
`UrielHub.lua` é um hub de executor autocontido. Toda a UI é construída em runtime na `CoreGui` (com fallback pra `PlayerGui`), sem `require`, sem `loadstring` e sem arquivo externo. O script expõe uma tela de key gate antes de qualquer feature carregar e, depois de validada, monta um painel arrastável com 15 módulos organizados em 6 categorias.

Toda feature numérica usa slider de **0 a 1000**, com cada módulo remapeando o valor pra sua faixa útil internamente.

### Features

| Categoria | Feature | Tipo | Descrição |
|---|---|---|---|
| **ESP** | Enabled / Box / Name / Distance / Team Check | Toggles | Renderiza Highlight e BillboardGui nos jogadores. |
| **ESP** | Range / Power | Sliders 0–1000 | Distância máxima e opacidade. |
| **Aimbot** | Enabled / Team Check | Toggles | Camera-lerp suave (segure RMB). |
| **Aimbot** | Power / FOV | Sliders 0–1000 | Velocidade do lerp e raio em pixels (40–400). |
| **Movement** | Fly (`F`) | Toggle | WASD + Space/Ctrl no eixo da câmera. |
| **Movement** | Speed / Jump / InfJump / Noclip | Toggle / Slider | Ajustes de física do personagem. |
| **Physics** | Gravity / Hitbox Expander | Toggle / Slider | Multiplicador de gravidade e tamanho do hitbox. |
| **Visuals** | Fullbright / No Fog / Camera FOV | Toggle / Slider | Alterações de iluminação e câmera. |
| **Utility** | Anti-AFK / Click TP / Freeze Others / Rejoin | Toggle / Botão | Utilitários gerais. |

### Key System
O script exige uma chave antes de carregar o hub.
- **Formato:** `XJ-<número>`
- **Aceita:** Qualquer valor de **0 a 9999** (1 a 4 dígitos).
- **Exemplos válidos:** `XJ-0`, `XJ-42`, `XJ-1337`, `XJ-9999`.
- **Sem geração automática:** A validação é feita por regex e verificação de range.

### Instalação
1. Abra seu executor de Roblox.
2. Cole o conteúdo de `UrielHub.lua`.
3. Execute o script.
4. Insira uma chave válida no gate inicial.
5. A UI abrirá no canto superior esquerdo (arraste para mover).

### Configuração
A tabela `Config` no topo do script concentra todos os defaults (Power, Range, Keybind, etc). Alterar esses valores antes de executar define o estado inicial da UI.

### Paleta
| Uso | Hex |
|---|---|
| Fundo | `#0A0A0A` |
| Painel | `#121212` |
| Accent | `#E01414` |
| Texto | `#F0F0F0` |

---

## 🇺🇸 English

### Overview
`UrielHub.lua` is a self-contained executor hub. The entire UI is built at runtime on `CoreGui` (with `PlayerGui` fallback), with no `require`, no external `loadstring`, and no external files. The script shows a key gate before any feature loads and, once verified, builds a draggable panel with 15 modules organized into 6 categories.

Every numerical feature uses a **0 to 1000** slider, with each module remapping the value to its useful range internally.

### Features

| Category | Feature | Type | Description |
|---|---|---|---|
| **ESP** | Enabled / Box / Name / Distance / Team Check | Toggles | Renders Highlight and BillboardGui on players. |
| **ESP** | Range / Power | Sliders 0–1000 | Max distance and fill opacity. |
| **Aimbot** | Enabled / Team Check | Toggles | Smooth camera-lerp (hold RMB). |
| **Aimbot** | Power / FOV | Sliders 0–1000 | Lerp speed and pixel radius (40–400). |
| **Movement** | Fly (`F`) | Toggle | WASD + Space/Ctrl relative to camera. |
| **Movement** | Speed / Jump / InfJump / Noclip | Toggle / Slider | Character physics adjustments. |
| **Physics** | Gravity / Hitbox Expander | Toggle / Slider | Gravity multiplier and hitbox scaling. |
| **Visuals** | Fullbright / No Fog / Camera FOV | Toggle / Slider | Lighting and camera tweaks. |
| **Utility** | Anti-AFK / Click TP / Freeze Others / Rejoin | Toggle / Button | General utilities. |

### Key System
The script requires a key before loading the hub.
- **Format:** `XJ-<number>`
- **Accepts:** Any value from **0 to 9999** (1 to 4 digits).
- **Valid examples:** `XJ-0`, `XJ-42`, `XJ-1337`, `XJ-9999`.
- **No auto-generation:** Validation is done purely via regex and range checking.

### Installation
1. Open your Roblox executor.
2. Paste the contents of `UrielHub.lua`.
3. Execute the script.
4. Enter a valid key in the initial gate.
5. The UI will open in the top-left corner (drag to move).

### Configuration
The `Config` table at the top of the script holds all defaults (Power, Range, Keybind, etc). Changing these values before executing sets the initial UI state.

### Palette
| Usage | Hex |
|---|---|
| Background | `#0A0A0A` |
| Panel | `#121212` |
| Accent | `#E01414` |
| Text | `#F0F0F0` |

---

## 🇪🇸 Español

### Descripción General
`UrielHub.lua` es un hub de ejecutor autocontenido. Toda la interfaz se construye en tiempo de ejecución en `CoreGui` (con fallback a `PlayerGui`), sin `require`, sin `loadstring` externo y sin archivos externos. El script muestra un key gate antes de que se cargue cualquier función y, una vez verificado, construye un panel arrastrable con 15 módulos organizados en 6 categorías.

Cada función numérica usa un slider de **0 a 1000**, y cada módulo reasigna el valor a su rango útil internamente.

### Funciones

| Categoría | Función | Tipo | Descripción |
|---|---|---|---|
| **ESP** | Enabled / Box / Name / Distance / Team Check | Toggles | Renderiza Highlight y BillboardGui en los jugadores. |
| **ESP** | Range / Power | Sliders 0–1000 | Distancia máxima y opacidad. |
| **Aimbot** | Enabled / Team Check | Toggles | Lerp de cámara suave (mantén RMB). |
| **Aimbot** | Power / FOV | Sliders 0–1000 | Velocidad del lerp y radio en píxeles (40–400). |
| **Movement** | Fly (`F`) | Toggle | WASD + Space/Ctrl relativo a la cámara. |
| **Movement** | Speed / Jump / InfJump / Noclip | Toggle / Slider | Ajustes de física del personaje. |
| **Physics** | Gravity / Hitbox Expander | Toggle / Slider | Multiplicador de gravedad y tamaño del hitbox. |
| **Visuals** | Fullbright / No Fog / Camera FOV | Toggle / Slider | Ajustes de iluminación y cámara. |
| **Utility** | Anti-AFK / Click TP / Freeze Others / Rejoin | Toggle / Botón | Utilidades generales. |

### Sistema de Clave
El script requiere una clave antes de cargar el hub.
- **Formato:** `XJ-<número>`
- **Acepta:** Cualquier valor de **0 a 9999** (1 a 4 dígitos).
- **Ejemplos válidos:** `XJ-0`, `XJ-42`, `XJ-1337`, `XJ-9999`.
- **Sin generación automática:** La validación se realiza por regex y verificación de rango.

### Instalación
1. Abre tu ejecutor de Roblox.
2. Pega el contenido de `UrielHub.lua`.
3. Ejecuta el script.
4. Introduce una clave válida en el gate inicial.
5. La interfaz se abrirá en la esquina superior izquierda (arrastra para mover).

### Configuración
La tabla `Config` en la parte superior del script contiene todos los valores predeterminados (Power, Range, Keybind, etc). Cambiar estos valores antes de ejecutar establece el estado inicial de la UI.

### Paleta
| Uso | Hex |
|---|---|
| Fondo | `#0A0A0A` |
| Panel | `#121212` |
| Acento | `#E01414` |
| Texto | `#F0F0F0` |

---
*Feito para ser colado inteiro. Se quiser separar em `docs/` ou gerar um `.md` separado para cada idioma, é só pedir.*
