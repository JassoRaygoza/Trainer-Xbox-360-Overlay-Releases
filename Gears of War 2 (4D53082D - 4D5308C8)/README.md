# Gears of War 2 (`0x4D53082D` / `0x4D5308C8`)

![Gears of War 2 Overlay](../images/gears2.png)

Native UE3 trainer for **Gears of War 2** on Xbox 360, supporting both **Normal (Base / TU6 — `4D53082D`)** and **Japan (`4D5308C8`)**.

## Supported Versions & Title IDs
- **Normal (Base & Title Update 6)**: `4D53082D`
- **Japan**: `4D5308C8`

## Controls
- **Open / Close Overlay**: `Back + D-Pad Down`
- **Toggle Option**: `A`
- **Adjust Multi-Step Option (`Weapon Damage` / `Horde EXP`)**: `D-Pad Left / Right` or `A`

## Options
1. **Infinite Ammo (All Weapons)** (`OFF` / `ON`)
   - Works across **all `GearWeapon` subclasses** (Lancer, Gnasher, Snub, Longshot, Torque Bow, Boomshot, Mulcher, Mortar, Scorcher, Gorgon, Grenades, Troika, etc.).
   - Prevents magazine depletion (`AmmoUsedCount = 0`) and keeps `SpareAmmoCount` topped up.
2. **God Mode (Infinite Health)** (`OFF` / `ON`)
   - Persistent controller-level invulnerability (`bGodMode`), completely independent of equipped weapon (switching weapons or being unarmed never disables it).
3. **Weapon Damage** (`NORMAL` / `DOUBLE` / `INSTANT`)
   - `NORMAL`: Restores original weapon damage.
   - `DOUBLE`: `2x` base weapon damage.
   - `INSTANT`: `1,000,000` instant-kill damage.
4. **360 Hit Anywhere (No-Aim Bullets)** (`OFF` / `ON`)
   - Pure 360-degree bullet redirection via `GearPC.GetAdjustedAimFor` (hip-fire and aiming, **without** moving your camera or crosshair).
   - Eliminates weapon spread across both Normal and Japan builds.
5. **Horde: 4 COG Allies (Seek + x5)** (`OFF` / `ON`)
   - Spawns up to **4 friendly COG bots** in any Horde mode/difficulty/map (Solo, Split-Screen, System Link, or Private Xbox Live as **host**; `5 - NumPlayers - NumBots`).
   - Buffs allies with God Mode, headshots, zero aim error, instant damage, infinite ammo, and aggressive seek AI (detaches `TetherActor` and assigns nearest living enemies so bots actively hunt across the map).
   - **Seriously 2.0 x5**: Every enemy killed in Horde (by you or your COG allies) credits **5 kills** (`1 kill = 5 kills`) toward the *Seriously 2.0* counter (`0x10000018`).
6. **Horde: EXP Multiplier** (`x1` .. `x10`)
   - Multiplies `XPCasual`, `XPNormal`, `XPHardcore`, and `XPInsane` by `1x` up to `10x` (`x1` restores the original 50 / 75 / 100 / 125 values).
7. **Disable All & Restore** (`ACTION`)
   - Cleanly disables all active cheats and restores all modified UE3 properties and UnrealScript bytecode.
