# Trainer Overlay by Skorm

Official release binaries for **Trainer Overlay by Skorm** (Xbox 360 in-game overlay & native trainer plugin).

<p align="center">
  <img src="./images/alanwake.png" alt="Trainer Overlay by Skorm" width="520" />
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

## Custom Cheat Tables (`.ini`)
Also supports per-title `.ini` cheat tables placed in:
- `Usb0:\XenonPulse\Cheats\<TitleID>.ini`
- `Game:\Cheats\<TitleID>.ini`
