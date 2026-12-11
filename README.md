# tauzend cs2 config

| File | what |
|------|------------|
| `autoexec.cfg` | My autoexec |
| `cs2_user_keys_0_slot0.vcfg` | Keybinds |
| `cs2_user_convars_0_slot0.vcfg` | In-game settings (crosshair, sens, viewmodel, HUD) |
| `cs2_machine_convars.vcfg` | PC-specific settings (audio, some graphics) |
| `cs2_video.txt` | Video settings |

## Setting up on a new PC

1. Install CS2 and launch it once, then close it.
2. Close cs2
3. **Copy the `.cfg` files** (`tauzend.cfg`) to:
   ```
   Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\
   ```
4. **Copy the `.vcfg` and `.txt` files** to:
   ```
   Steam\userdata\<SteamID>\730\local\cfg\
   ```
5. **Set launch options**: Steam → right-click CS2 → Properties → Launch Options:
   ```
   +exec autoexec
   ```
6. Launch CS2 and check that the crosshair, sens and binds are right.

## If the settings get reset

Steam Cloud probably overwrote them. Close CS2, copy the files again, and launch.
If it keeps happening: Steam → CS2 → Properties → General → turn off Steam Cloud, copy again, launch once, then turn Steam Cloud back on.
