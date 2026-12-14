# Trainer Overlay by Skorm

Official release binaries for **Trainer Overlay by Skorm** (`XenonPulse.xex`) — Xbox 360 in-game overlay & native PowerPC trainer plugin for **RGH / BadUpdate / BadAvatar**.

[Join the XenonPulse Discord](https://discord.gg/3eUf3jpB) for release updates, bug reports, and trainer showcases.

[Request a trainer](#request-a-trainer) · [Solicitar un trainer](#solicitar-un-trainer)

<p align="center">
  <img src="./images/gears2.png" alt="Trainer Overlay by Skorm" width="520" />
</p>

<p align="center">
  <a href="https://ko-fi.com/skormvt">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi" />
  </a>
</p>

---

## Requirements & Compatibility

- **Console:** Xbox 360 with **RGH / JTAG / BadUpdate / BadAvatar** and **DashLaunch** installed.

---

## Installation (Step-by-Step)

### Step 1: Download `XenonPulse.xex`
1. Go to the **[Latest Release](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/releases/latest)**.
2. Download **`XenonPulse.xex`**.

### Step 2: Copy to your Console (USB or Internal HDD)
Create a `Plugins` folder and copy `XenonPulse.xex` into one of these paths:
- **USB Drive**: `Usb0:\Plugins\XenonPulse.xex`
- **Internal HDD**: `Hdd1:\Plugins\XenonPulse.xex`

*(You can copy it using a USB drive on PC or via FTP in Aurora).*

### Step 3: Load it as a DashLaunch Plugin
Choose either option:
- **Option A — Edit `launch.ini`** (recommended):
  Open your `launch.ini` (in the root of `Usb0:\` or `Hdd1:\`) and add `XenonPulse.xex` to an empty plugin slot under `[Plugins]`:
  ```ini
  [Plugins]
  plugin1 =
  plugin2 =
  plugin3 = Usb:\Plugins\XenonPulse.xex
  ```
  *(Use `Hdd1:\Plugins\XenonPulse.xex` if you placed it on the internal hard drive, and do **not** overwrite existing stealth/network plugins in `plugin1` or `plugin2`).*

- **Option B — Using DashLaunch GUI on Xbox 360**:
  1. Launch **DashLaunch** on your Xbox 360.
  2. Go to **Plugins** -> select an empty slot (e.g. `plugin3`).
  3. Browse to `Usb0:\Plugins\XenonPulse.xex` (or `Hdd1:\Plugins\XenonPulse.xex`).
  4. Press **RB**, select your storage device, and press **X** to **Save `launch.ini`**.

### Step 4: Reboot & Play
1. Reboot your Xbox 360 (or run BadUpdate / BadAvatar) so DashLaunch loads the plugin.
2. Launch any supported game — a small notification will appear when the trainer is ready.

---

## Controls

| Action | Button |
| :--- | :--- |
| **Open / Close Trainer Overlay** | `Back + D-Pad Down` |
| **Navigate Options** | `D-Pad Up / Down` |
| **Toggle / Activate Cheat** | `A` |
| **Adjust Multi-Step Values (`<` `>`)** | `D-Pad Left / Right` |
| **Switch Language (9 languages)** | `LT` (`EN`, `ES`, `PT`, `FR`, `DE`, `IT`, `RU`, `JA`, `ZH`) |
| **In-Console Auto-Updater** | `RT` (when `[UPD]` appears in the header) |
| **Close Overlay** | `B` |

---

## Supported Native Trainers
- [Alan Wake (`4D530805`)](./Alan%20Wake%20(4D530805)/README.md)
- [Assassin's Creed Rogue (`555308CE`)](./Assassins%20Creed%20Rogue%20(555308CE)/README.md)
- [Call of Duty: Modern Warfare 3 (`415608CB`)](./Call%20of%20Duty%20Modern%20Warfare%203%20(415608CB)/README.md)
- [Call of Duty: World at War (`4156081C`)](./Call%20of%20Duty%20World%20at%20War%20(4156081C)/README.md)
- [Gears of War (`4D5307D5`)](./Gears%20of%20War%20(4D5307D5)/README.md)
- [Gears of War 2 (`4D53082D` / `4D5308C8`)](./Gears%20of%20War%202%20(4D53082D%20-%204D5308C8)/README.md)
- [Guitar Hero III: Legends of Rock (`415607F7`)](./Guitar%20Hero%20III%20Legends%20of%20Rock%20(415607F7)/README.md)
- [Halo: Reach (`4D53085B`)](./Halo%20Reach%20(4D53085B)/README.md)
- [MagnaCarta 2 (`4E4D07FA`)](./MagnaCarta%202%20(4E4D07FA)/README.md)
- [Pure (`425607D9`)](./Pure%20(425607D9)/README.md)
- [The Beatles: Rock Band (`454108B1`)](./The%20Beatles%20Rock%20Band%20(454108B1)/README.md)

## Request a trainer

Check the supported trainers above and [search open requests](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/issues?q=is%3Aissue+is%3Aopen+label%3Atrainer-request) for your game and version. If there is already a request, give it a 👍 or add your version details in the same thread.

[Open the trainer request form](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/issues/new?template=trainer-request.yml). Submit one request per game and describe the options you would like, one per line. Include the Title ID, Media ID, and Title Update (TU) if you know them.

## Custom Cheat Tables (`.ini`)
Also supports per-title `.ini` cheat tables placed in:
- `Usb0:\XenonPulse\Cheats\<TitleID>.ini`
- `Game:\Cheats\<TitleID>.ini`

---

## Support the Project
If you enjoy **Trainer Overlay by Skorm** and want to support future trainers and updates, you can buy me a coffee on Ko-fi:

<p align="left">
  <a href="https://ko-fi.com/skormvt">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi" />
  </a>
</p>

---

# Español — Trainer Overlay by Skorm

Binarios oficiales de **Trainer Overlay by Skorm** (`XenonPulse.xex`) — overlay dentro del juego y plugin de trainers nativos en PowerPC para Xbox 360 con **RGH / BadUpdate / BadAvatar**.

[Únete al Discord de XenonPulse](https://discord.gg/3eUf3jpB) para ver las novedades, reportar fallos y compartir demostraciones de trainers.

## Requisitos y Compatibilidad

- **Consola:** Xbox 360 con **RGH / JTAG / BadUpdate / BadAvatar** y **DashLaunch** instalado.

---

## Instalación (Paso a Paso)

### Paso 1: Descargar `XenonPulse.xex`
1. Ve al **[Último Release](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/releases/latest)**.
2. Descarga **`XenonPulse.xex`**.

### Paso 2: Copiar a tu Consola (USB o Disco Interno)
Crea una carpeta `Plugins` y copia `XenonPulse.xex` en una de estas rutas:
- **Memoria USB**: `Usb:\Plugins\XenonPulse.xex`
- **Disco Interno**: `Hdd1:\Plugins\XenonPulse.xex`

*(Puedes copiarlo conectando la USB a la PC o por FTP desde Aurora).*

### Paso 3: Cargarlo como Plugin en DashLaunch
Elige una de estas dos opciones:
- **Opción A — Editar `launch.ini`** (recomendado):
  Abre tu archivo `launch.ini` (en la raíz de `Usb0:\` o `Hdd1:\`) y agrega `XenonPulse.xex` en una ranura libre dentro de `[Plugins]`:
  ```ini
  [Plugins]
  plugin1 =
  plugin2 =
  plugin3 = Usb:\Plugins\XenonPulse.xex
  ```
  *(Usa `Hdd1:\Plugins\XenonPulse.xex` si lo pusiste en el disco interno, y **no** sobrescribas tus plugins de stealth o red en `plugin1` o `plugin2`).*

- **Opción B — Desde DashLaunch en Xbox 360**:
  1. Abre **DashLaunch** en tu Xbox 360.
  2. Entra a **Plugins** -> elige una ranura vacía (por ejemplo `plugin3`).
  3. Busca `Usb0:\Plugins\XenonPulse.xex` (o `Hdd1:\Plugins\XenonPulse.xex`).
  4. Pulsa **RB**, selecciona tu dispositivo y pulsa **X** para **Guardar `launch.ini`**.

### Paso 4: Reiniciar y Jugar
1. Reinicia tu Xbox 360 (o ejecuta BadUpdate / BadAvatar) para que DashLaunch cargue el plugin.
2. Abre cualquier juego compatible — aparecerá una notificación pequeña cuando el trainer esté listo.

---

## Controles

| Acción | Botón |
| :--- | :--- |
| **Abrir / Cerrar Overlay del Trainer** | `Back + D-Pad Abajo` |
| **Navegar Opciones** | `D-Pad Arriba / Abajo` |
| **Activar / Desactivar Truco** | `A` |
| **Cambiar Valores (`<` `>`)** | `D-Pad Izquierda / Derecha` |
| **Cambiar Idioma (9 idiomas)** | `LT` (`EN`, `ES`, `PT`, `FR`, `DE`, `IT`, `RU`, `JA`, `ZH`) |
| **Actualizador Automático en Consola** | `RT` (cuando aparezca `[UPD]` en la cabecera) |
| **Cerrar Overlay** | `B` |

---

## Solicitar un trainer

Consulta la [lista de trainers disponibles](#supported-native-trainers) y [busca solicitudes abiertas](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/issues?q=is%3Aissue+is%3Aopen+label%3Atrainer-request) para tu juego y versión. Si ya hay una solicitud, puedes apoyarla con 👍 o añadir los datos de tu versión en el mismo hilo.

[Abre el formulario para solicitar un trainer](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/issues/new?template=trainer-request.yml). Envía una solicitud por juego y describe las opciones que te gustaría tener, una por línea. Incluye el Title ID, el Media ID y el Title Update (TU) si los conoces.

## Tablas de Trucos Personalizadas (`.ini`)
También es compatible con tablas `.ini` por juego colocadas en:
- `Usb0:\XenonPulse\Cheats\<TitleID>.ini`
- `Game:\Cheats\<TitleID>.ini`

---

## Apoya el Proyecto
Si te gusta **Trainer Overlay by Skorm** y quieres apoyar el desarrollo de nuevos trainers y actualizaciones, puedes invitarme un café en Ko-fi:

<p align="left">
  <a href="https://ko-fi.com/skormvt">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apóyame en Ko-fi" />
  </a>
</p>
