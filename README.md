# XenonPulse (`XenonPulse4611`) — Xbox 360 Trainer Overlay & Live Gears of War 3 Lobbies

<p align="center">
  <strong>Official release repository for <a href="https://jassoraygoza.github.io/Trainer-Xbox-360-Overlay-Releases/">XenonPulse</a> (<code>XenonPulse.xex</code>) by Skorm</strong><br/>
  Xbox 360 In-Game Trainer Overlay &amp; Native PowerPC Plugin for <strong>RGH / JTAG / BadUpdate / BadAvatar</strong>
</p>

<p align="center">
  <a href="https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/releases/latest"><strong>Download Latest Release</strong></a> ·
  <a href="https://jassoraygoza.github.io/Trainer-Xbox-360-Overlay-Releases/"><strong>Official Website</strong></a> ·
  <a href="https://discord.gg/3eUf3jpB"><strong>Join Discord</strong></a> ·
  <a href="#currently-hosting-live-gears-of-war-3-custom-lobbies"><strong>Live GOW3 Lobbies (GT: XenonPulse4611)</strong></a> ·
  <a href="#request-a-trainer"><strong>Request a Trainer</strong></a>
</p>

<p align="center">
  <img src="./images/gears2.png" alt="XenonPulse Xbox 360 Trainer Overlay by Skorm (XenonPulse4611)" width="520" />
</p>

<p align="center">
  <a href="https://ko-fi.com/skormvt">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support XenonPulse / Skorm on Ko-fi" />
  </a>
</p>

---

## Currently Hosting Live Gears of War 3 Custom Lobbies

> **Looking for `XenonPulse` or `XenonPulse4611` from an Xbox 360 Gears of War 3 match? You found the official home!**

I am **currently hosting live custom Gears of War 3 multiplayer lobbies** on Xbox 360!
Add my Xbox Live Gamertag **`XenonPulse4611`** to join anytime — retail Xbox 360, Xbox One, and Xbox Series X|S players can all join seamlessly with no mods required on your side.

### What's Running in `XenonPulse4611` Lobbies:
- **10v10 Chaos Team Deathmatch** — Expanded teams up to **10v10**, **60 Team Lives**, **1-second human respawn**, and smart bot backfill so matches stay packed.
- **Custom Gun Game Mode** — 14-weapon progression ladder ending on the **Frag Grenade**, execution demotion (getting executed drops you one weapon), anti-kill-steal down credit, and live in-game winner announcements.
- **Single-Weapon Custom Modes** — Rotating fun modes including Boomshot Only, Torque Bow Only, Longshot Only, Gnasher Only, and more.
- **Live Special Events (War Supporter Medal)** — Active Gears of War 3 multiplayer events so finishing full matches counts toward your **War Supporter Onyx Medal**, XP, and ribbons.
- **100% Fair Play & Automated Anti-Cheat** — Zero host cheats or advantages; pure skill only. Automated Host Guard instantly kicks and permanently bans cheaters using god mode, speedhack, modded weapon damage, rapid fire, spoofed gamertags, or blatant silent aim.
- **Coming Soon:** Custom **Gears of War: Judgment** lobbies!

**Want to join, report a bug, or vote on the next game mode?**
- **Xbox Live Gamertag:** `XenonPulse4611`
- **Discord Community:** [Join the XenonPulse Discord](https://discord.gg/3eUf3jpB)
- **Website:** [jassoraygoza.github.io/Trainer-Xbox-360-Overlay-Releases](https://jassoraygoza.github.io/Trainer-Xbox-360-Overlay-Releases/)

---

## Requirements & Compatibility

- **Console:** Xbox 360 with **RGH / JTAG / BadUpdate / BadAvatar** and **DashLaunch** installed.
- *(Note: You do **not** need a modded console to join **`XenonPulse4611`**'s live Gears of War 3 lobbies — only to run the `XenonPulse.xex` overlay plugin yourself.)*

---

## Installation (Step-by-Step)

### Step 1: Download `XenonPulse.xex`
1. Go to the **[Latest Release](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/releases/latest)**.
2. Download **`XenonPulse.xex`**.

### Step 2: Copy to your Console (USB or Internal HDD)
Create a `Plugins` folder and copy `XenonPulse.xex` into one of these paths:
- **USB Drive**: `Usb:\Plugins\XenonPulse.xex`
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
- [Gears of War 3 (`4D5308AB`) — 10v10, Gun Game, Events & Host Guard](./Gears%20of%20War%203%20(4D5308AB)/README.md)
- [Guitar Hero III: Legends of Rock (`415607F7`)](./Guitar%20Hero%20III%20Legends%20of%20Rock%20(415607F7)/README.md)
- [Halo: Reach (`4D53085B`)](./Halo%20Reach%20(4D53085B)/README.md)
- [MagnaCarta 2 (`4E4D07FA`)](./MagnaCarta%202%20(4E4D07FA)/README.md)
- [Pure (`425607D9`)](./Pure%20(425607D9)/README.md)
- [The Beatles: Rock Band (`454108B1`)](./The%20Beatles%20Rock%20Band%20(454108B1)/README.md)

## Frequently Asked Questions (FAQ)

- **Who is `XenonPulse4611` on Xbox Live?**
  `XenonPulse4611` is the official Xbox Live Gamertag of the **XenonPulse** project creator (Skorm), currently hosting daily public & custom **Gears of War 3** lobbies (10v10 TDM, Gun Game, Special Events / War Supporter) on Xbox 360.
- **Can I join `XenonPulse4611`'s Gears of War 3 lobbies on a regular Xbox One / Series X|S / Retail Xbox 360?**
  Yes! Just add **`XenonPulse4611`** on Xbox Live and join session in progress, or hop into the [XenonPulse Discord](https://discord.gg/3eUf3jpB).
- **Do matches in `XenonPulse4611` lobbies count toward War Supporter and Onyx Medals?**
  Yes — make sure to stay until the match ends so Xbox Live saves your XP, ribbons, weapon kills, and **War Supporter** event progress.

## Request a Trainer

Check the supported trainers above and [search open requests](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/issues?q=is%3Aissue+is%3Aopen+label%3Atrainer-request) for your game and version. If there is already a request, give it a 👍 or add your version details in the same thread.

[Open the trainer request form](https://github.com/JassoRaygoza/Trainer-Xbox-360-Overlay-Releases/issues/new?template=trainer-request.yml). Submit one request per game and describe the options you would like, one per line. Include the Title ID, Media ID, and Title Update (TU) if you know them.

## Custom Cheat Tables (`.ini`)
Also supports per-title `.ini` cheat tables placed in:
- `Usb0:\XenonPulse\Cheats\<TitleID>.ini`
- `Game:\Cheats\<TitleID>.ini`

---

## Support the Project
If you enjoy **XenonPulse (Trainer Overlay by Skorm)** or have fun in **`XenonPulse4611`**'s Gears of War 3 lobbies and want to support future trainers and custom modes, you can buy me a coffee on Ko-fi:

<p align="left">
  <a href="https://ko-fi.com/skormvt">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support XenonPulse on Ko-fi" />
  </a>
</p>

---

# Español — XenonPulse (`XenonPulse4611`) — Trainer Overlay para Xbox 360

Binarios oficiales de **XenonPulse — Trainer Overlay by Skorm** (`XenonPulse.xex`) — overlay dentro del juego y plugin de trainers nativos en PowerPC para Xbox 360 con **RGH / JTAG / BadUpdate / BadAvatar**.

- **Salas en vivo de Gears of War 3:** Agrega a **`XenonPulse4611`** en Xbox Live para unirte a partidas personalizadas 10v10, Gun Game, Eventos Especiales (Medalla Belicoso / War Supporter) y Anti-Cheat automático. *(Próximamente: Gears of War: Judgment).*
- [Únete al Discord de XenonPulse](https://discord.gg/3eUf3jpB) para ver las novedades, unirte a las salas, reportar fallos y compartir demostraciones de trainers.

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
Si te gusta **XenonPulse (Trainer Overlay by Skorm)** y quieres apoyar el desarrollo de nuevos trainers y actualizaciones, puedes invitarme un café en Ko-fi:

<p align="left">
  <a href="https://ko-fi.com/skormvt">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apóyame en Ko-fi" />
  </a>
</p>
