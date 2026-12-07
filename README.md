# XenonPulse-Releases

Official release binaries for **XenonPulse** (Xbox 360 in-game overlay & native trainer plugin by Skorm).

## Installation & Controls
- Copy `XenonPulse.xex` from the [latest release](https://github.com/JassoRaygoza/XenonPulse-Releases/releases/latest) to `Usb0:\Plugins\XenonPulse.xex` or `Hdd1:\Plugins\XenonPulse.xex` and load it as a DashLaunch plugin.
- **Open / Close Overlay**: `Back + D-Pad Down`
- **Switch Language (9 languages)**: `LT` inside the overlay (`EN`, `ES`, `PT`, `FR`, `DE`, `IT`, `RU`, `JA`, `ZH`)
- **In-Console Auto-Updater**: Press `RT` when `[UPD]` appears in the header (verified via TLS 1.2 + SHA-256 + XEX2).

---

## Supported Native Trainers

### 1. The Beatles: Rock Band (`0x454108B1`)
Automatically enables **Xbox 360 controllers**, **Xbox Series X controllers**, and **real Xbox 360 guitars** on launch:
- **Instrument (P1 Controller)** (`◀ ▶` / `A`): Switch between `GUITAR`, `DRUMS`, or `VOCALS`
- **Auto-Play My Instrument (P1 BOT)**: Toggle automatic play for P1 (off by default for manual play)
- **Bandmate BOTs (3 Instruments)**: Join & automate the other 3 band instruments (including 3 virtual microphones)
- **Co-op Beatlemania (D-Pad Up)** (`◀ ▶` / `A`): Switch between `1x1` (per-instrument rotation) or `ALL` (simultaneous 4-player deploy)
- **No Fail (Co-op Quickplay)**: Native Co-op Quickplay No Fail

### 2. Guitar Hero III: Legends of Rock (`0x415607F7`)
- **Auto-Play (Solo)**
- **Co-op Single Pad**
- **Max Score**
- **Star Power x8**
- **No Fail**
- **Fast Notes x4**

### 3. Assassin's Creed Rogue (`0x555308CE`)
- **Max Fleet Resources**
- **Max Fleet Ship Health**
- **Auto-Collect**
- **No-Clip (Ghost)**
- **Auto Optional Objectives**
- **Infinite Ship Health (Morrigan)**
- **Invisible Ship**
- **Complete Abstergo Challenges**

### 4. MagnaCarta 2 (`0x4E4D07FA`)
Full 23-option categorized trainer across **Quests**, **Party**, **Inventory**, **Progress**, and **Extras** (including Quest Guide, Area Quests, Quest Cutoffs, Quest Map, Auto-Pickup, Route Catalog, Health, Damage, Restore HP, Power Kan, Chain Assist, Add Sid, Experience, Add SP, Refill Consumables, Weapons, Armor, Accessories, Kamonds, Recipes, DLC Weapons, and Progress).

---

## Custom Cheat Tables (`.ini`)
XenonPulse also supports per-title `.ini` cheat tables placed in:
- `Usb0:\XenonPulse\Cheats\<TitleID>.ini`
- `Game:\Cheats\<TitleID>.ini`
