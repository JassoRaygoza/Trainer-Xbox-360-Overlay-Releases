# Trainer Xbox 360 Overlay — Releases

Official release binaries for **Trainer Xbox 360 Overlay** (formerly *XenonPulse*, an Xbox 360 in-game overlay & native trainer plugin by Skorm).

<p align="center">
  <img src="./images/gears2.png" alt="Gears of War 2 Trainer Overlay" width="430" />
  <img src="./images/beatles.png" alt="The Beatles: Rock Band Trainer Overlay" width="430" />
</p>
<p align="center">
  <img src="./images/gh3.png" alt="Guitar Hero III Trainer Overlay" width="430" />
  <img src="./images/rogue.png" alt="Assassin's Creed Rogue Trainer Overlay" width="430" />
</p>
<p align="center">
  <img src="./images/mc2.png" alt="MagnaCarta 2 Trainer Overlay" width="600" />
</p>

## Installation (Step-by-Step)

**Requirements:** Xbox 360 with **RGH / JTAG** (or BadUpdate) and **DashLaunch** installed.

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
  plugin3 = Usb0:\Plugins\XenonPulse.xex
  ```
  *(Use `Hdd1:\Plugins\XenonPulse.xex` if you placed it on the internal hard drive, and do **not** overwrite existing stealth/network plugins in `plugin1` or `plugin2`).*

- **Option B — Using DashLaunch GUI on Xbox 360**:
  1. Launch **DashLaunch** on your Xbox 360.
  2. Go to **Plugins** -> select an empty slot (e.g. `plugin3`).
  3. Browse to `Usb0:\Plugins\XenonPulse.xex` (or `Hdd1:\Plugins\XenonPulse.xex`).
  4. Press **RB**, select your storage device, and press **X** to **Save `launch.ini`**.

### Step 4: Reboot & Play
1. Reboot your Xbox 360 so DashLaunch loads the plugin.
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

Each game has its own folder with full documentation and screenshots:

1. **[Gears of War 2 (`4D53082D` / `4D5308C8`)](./Gears%20of%20War%202%20(4D53082D%20-%204D5308C8)/README.md)** — Normal (Base/TU6) & Japan: Infinite Ammo (All Weapons), Persistent God Mode, Weapon Damage (`NORMAL`/`DOUBLE`/`INSTANT`), 360 Hit Anywhere (No-Aim Bullets), Horde 4 COG Allies (Aggressive Seek + Seriously 2.0 `x5`), Horde EXP (`x1`..`x10`), Disable All & Restore.
2. **[The Beatles: Rock Band (`454108B1`)](./The%20Beatles%20Rock%20Band%20(454108B1)/README.md)** — Auto-Controller & Real Guitar Support, Instrument Selector (`GUITAR`/`DRUMS`/`VOCALS`), Auto-Play P1 BOT, 3 Bandmate BOTs, Co-op Beatlemania (`1x1`/`ALL`), No Fail.
3. **[Guitar Hero III: Legends of Rock (`415607F7`)](./Guitar%20Hero%20III%20Legends%20of%20Rock%20(415607F7)/README.md)** — Auto-Play (Solo), Co-op Single Pad, Max Score, Star Power x8, No Fail, Fast Notes x4.
4. **[Assassin's Creed Rogue (`555308CE`)](./Assassins%20Creed%20Rogue%20(555308CE)/README.md)** — Max Fleet Resources, Max Fleet Ship Health, Auto-Collect, No-Clip (Ghost), Auto Optional Objectives, Infinite Ship Health, Invisible Ship, Complete Abstergo Challenges.
5. **[MagnaCarta 2 (`4E4D07FA`)](./MagnaCarta%202%20(4E4D07FA)/README.md)** — 23-option categorized trainer across Quests, Party, Inventory, Progress, and Extras.

---

## Custom Cheat Tables (`.ini`)
Also supports per-title `.ini` cheat tables placed in:
- `Usb0:\XenonPulse\Cheats\<TitleID>.ini`
- `Game:\Cheats\<TitleID>.ini`
