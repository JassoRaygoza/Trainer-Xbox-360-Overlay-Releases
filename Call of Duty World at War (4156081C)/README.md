# Call of Duty: World at War (`0x4156081C`)

Native PowerPC trainer for **Call of Duty: World at War** on Xbox 360 (`Title ID: 4156081C`) — supports **Campaign**, **Nazi Zombies**, and **Multiplayer (TU7)**.

## Supported Version
- **Retail Single-Player / Nazi Zombies (`default.xex`)**: `4156081C` (signature-scanned PPC hooks & patches; verified on TU7).
- **Retail Multiplayer (`default_mp.xex`)**: `4156081C` (verified on TU7; Force Host, Bot Warfare, and EXP Multiplier `x1`–`x30`).

## Controls
- **Open / Close Overlay**: `Back + D-Pad Down`
- **Toggle / Activate Option**: `A`
- **Select Presets / EXP Multiplier (`<` `>`)**: `D-Pad Left / Right`

## Options
1. **God Mode** (`OFF` / `ON`)
   - Full invulnerability with no hit-markers or flinch (`FL_GODMODE` + `takedamage=0` + `G_Damage` filter).
2. **Inf. Ammo** (`OFF` / `ON`)
   - Reserve weapon ammo does not decrease on reload (including single-shell reloads).
3. **No Reload** (`OFF` / `ON`)
   - Current magazine never runs dry while firing.
4. **Inf. Grenades** (`OFF` / `ON`)
   - Frag, smoke, Molotov, and special grenades do not get consumed.
5. **One Hit Kill** (`OFF` / `ON`)
   - Eliminates enemies and zombies in 1 bullet (bypasses `Actor_CheckDeathSections` 1 HP clamp).
6. **Super Precision (Magic Bullets)** (`OFF` / `ON`)
   - Redirects fired rounds directly toward the nearest enemy/zombie.
7. **Unlimited Sprint** (`OFF` / `ON`)
   - Enables native `player_sprintUnlimited` for infinite sprinting.
8. **Auto-Collect Death Cards** (`OFF` / `ON`)
   - Unlocks all 13 Campaign Death Cards (`cheat_items_set1 = 0x1FFF`).
9. **Zombies: Add Points** (`+10K` / `+50K` / `+100K` / `MAX`)
   - Use `D-Pad Left / Right` to choose the amount and press `A` to add points immediately (updates both score and HUD).
10. **Zombies: Box Weapon** (`<` `>` + `A`)
    - Use `D-Pad Left / Right` to cycle through Mystery Box / Wonder Weapons **available in the current map** (Ray Gun, Wunderwaffe DG-2, PPSh-41, MG42, Browning, STG-44, FG42, PTRS-41, Flamethrower, Panzerschreck, Monkey Bomb, plus Pack-a-Punch variants where loaded) and press `A` to equip it directly in your hand with full ammo.
11. **MP: Force Host (Public)** (`OFF` / `ON`)
    - Forces public match hosting, lowers lobby timers/min players, and auto-fills free slots with bots.
12. **MP: Add Bots** (`Fill Lobby` / `+1 Bot` / `+3 Bots` / `+5 Bots` / `+9 Bots`)
    - Use `D-Pad Left / Right` to choose bot count and press `A` to spawn bots that auto-select team & class.
13. **MP: Bots Move & Shoot** (`OFF` / `ON`)
    - Enables bot movement and combat AI in Multiplayer matches.
14. **MP: EXP Multiplier** (`x1` – `x30`)
    - Use `D-Pad Left / Right` (or `A`) to set the Multiplayer EXP multiplier up to `x30` for fast leveling, with full After Action Report rank/XP sync.
15. **Disable All & Restore** (`ACTION`)
    - Cleanly disables all active cheats and restores original PPC instructions, hooks, and dvars.

---

# Español — Call of Duty: World at War (`0x4156081C`)

Trainer nativo PowerPC para **Call of Duty: World at War** en Xbox 360 (`Title ID: 4156081C`) — compatible con **Campaña**, **Nazi Zombies** y **Multijugador (TU7)**.

## Opciones
1. **Modo Dios** (`OFF` / `ON`) — Invulnerabilidad total sin hit-markers ni retroceso.
2. **Munición Infinita** (`OFF` / `ON`) — La munición de reserva no disminuye al recargar.
3. **Sin Recarga** (`OFF` / `ON`) — El cargador actual nunca se vacía.
4. **Granadas Infinitas** (`OFF` / `ON`) — Granadas y explosivos ilimitados.
5. **Muerte de 1 Disparo** (`OFF` / `ON`) — Elimina enemigos y zombis de 1 sola bala.
6. **Súper Precisión (Balas Mágicas)** (`OFF` / `ON`) — Redirige tus disparos al enemigo/zombi más cercano.
7. **Sprint Infinito** (`OFF` / `ON`) — Corre de forma ilimitada sin cansarte.
8. **Auto-Recolectar Death Cards** (`OFF` / `ON`) — Desbloquea las 13 Death Cards de la Campaña.
9. **Zombies: Añadir Puntos** (`+10K` / `+50K` / `+100K` / `MAX`) — Elige con `Izquierda / Derecha` y pulsa `A` para sumar puntos con actualización inmediata en el HUD.
10. **Zombies: Arma de Caja** (`<` `>` + `A`) — Elige con `Izquierda / Derecha` entre las armas **disponibles en el mapa actual** (Ray Gun, Wunderwaffe, PPSh-41, MG42, PTRS-41, Lanzallamas, Monkey Bomb, versiones Pack-a-Punch, etc.) y pulsa `A` para recibirla directo en la mano con munición llena.
11. **MP: Force Host (Pública)** (`OFF` / `ON`) — Fuerza ser host en públicas, reduce tiempos de lobby y rellena huecos libres con bots.
12. **MP: Añadir Bots** (`Fill Lobby` / `+1 Bot` / `+3 Bots` / `+5 Bots` / `+9 Bots`) — Elige cantidad y pulsa `A` para añadir bots con equipo y clase automáticos.
13. **MP: Bots Activos** (`OFF` / `ON`) — Activa el movimiento y disparo de los bots en Multijugador.
14. **MP: Multiplicador EXP** (`x1` – `x30`) — Elige con `Izquierda / Derecha` (o `A`) un multiplicador de EXP hasta `x30` para subir de nivel rápido con sincronización del After Action Report.
15. **Desactivar Todo y Restaurar** (`ACCIÓN`) — Restaura limpiamente todos los parches, hooks y dvars originales.
