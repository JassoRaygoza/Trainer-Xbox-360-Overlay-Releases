# Call of Duty: World at War (`0x4156081C`)

Native PowerPC trainer for **Call of Duty: World at War** on Xbox 360 (`Title ID: 4156081C`) — supports **Campaign** and **Nazi Zombies**.

## Supported Version
- **Retail Single-Player / Nazi Zombies (`default.xex`)**: `4156081C` (signature-scanned PPC hooks & patches; verified on TU7).

## Controls
- **Open / Close Overlay**: `Back + D-Pad Down`
- **Toggle / Activate Option**: `A`
- **Select Points Preset / Box Weapon (`<` `>`)**: `D-Pad Left / Right`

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
11. **Disable All & Restore** (`ACTION`)
    - Cleanly disables all active cheats and restores original PPC instructions, hooks, and dvars.

---

# Español — Call of Duty: World at War (`0x4156081C`)

Trainer nativo PowerPC para **Call of Duty: World at War** en Xbox 360 (`Title ID: 4156081C`) — compatible con **Campaña** y **Nazi Zombies**.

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
11. **Desactivar Todo y Restaurar** (`ACCIÓN`) — Restaura limpiamente todos los parches, hooks y dvars originales.
