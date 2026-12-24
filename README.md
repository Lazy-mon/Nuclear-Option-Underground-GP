# Underground GP

**Nuclear Option 0.35.4 · Windows x64 · GP v0.24.1**

> This project is an unofficial community modification and is not affiliated with, sponsored by, or endorsed by Shockfront Studios Pty Ltd. Original Nuclear Option assets, vehicle designs, audio, and code are Copyright Shockfront Studios Pty Ltd 2026. All rights reserved.
>
> Nuclear Option and Shockfront Studios are trademarks or registered trademarks of Shockfront Studios Pty Ltd. Original mod content and all other trademarks belong to their respective owners. [Nuclear Option EULA, section 5](https://store.steampowered.com//eula/2168680_eula_0)

![A Revoker on the grid as five lights turn green above the open tunnel gate](start.jpg)

The clock starts on green. Get the FS-12 airborne, tuck the gear away and thread the blue lights through three laps of the mountain. A clean run takes you through the fans, the vertical section and three maze gates before the start line comes back into view.

### Download

Open **Releases → v0.24.1 → Assets** and download **Underground-GP-v0.24.1-NO-0.35.4-win64.zip** (304.69 MB). GitHub’s automatic source archives only contain the project page.

You need a licensed Windows copy of **Nuclear Option 0.35.4** and **[BepInEx 5.4.23.4 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.4)**. The loader checks for `11f64f2adfb3` in the game’s `build-hash.txt`. A later patch needs a matching GP build. The ZIP includes the GP map loader, track, world, race timer and two missions. No separate map loader or Ground Control mod is required. This build leaves out the optional music mod.

### Install

1. Close the game. In Steam, open **Nuclear Option → Manage → Browse local files**. This is the folder that contains `NuclearOption.exe`. If you already use GP, first move the three old GP plugin folders and the two corresponding mission folders to a backup outside the game and profile. Keep backups of your settings.
2. If you need BepInEx, follow the [Windows installation guide](https://docs.bepinex.dev/articles/user_guide/installation/index.html) for the x64 build linked above. Launch the game once, then close it. If you already have this version, keep it.
3. Extract the GP ZIP to a temporary folder. Copy the three folders from `Nuclear Option\BepInEx\plugins` into the game’s `BepInEx\plugins` folder. You should now have `GP22Map\GP22Map.dll`, `GP22Map\Underground-GP.nomap`, `TunnelGPWorld\` and `TunnelGPRace\` under `plugins`. Keep the data files with their DLLs.
4. Open `%USERPROFILE%\AppData\LocalLow\Shockfront\NuclearOption\Missions` in File Explorer. Create the final `Missions` folder if needed. Copy both complete mission folders from the ZIP’s matching path into it. Each folder contains its mission JSON and `meta.json`.
5. Launch Nuclear Option and select a mission below. The **v0.24** names in the menu are intentional.

If you used the old test kit, back up its `NOCustomMaps\maps\tunnel-run-course-v017.nomap` outside the plugins folder. Keep other maps and plugins intact. The new GP track lives inside `GP22Map`.

### Fly

| Mission | How it works |
| --- | --- |
| **Tunnel GP - Solo Speedrun v0.24** | One FS-12 Revoker, 60% fuel, three timed laps. Start the engine on the grid. The clock starts on green and keeps running during a pause. |
| **Tunnel GP - Multiplayer Practice v0.24** | Host from a game client. All pilots need the same package and game build. Join Boscali for one of eight Revoker grid slots. The gate stays open and practice is untimed. |

**Solo.** The first START crossing opens lap one. Follow the next gate shown on the HUD. Clear all 14 checkpoints in order and return through START to complete each lap. Losing the aircraft ends the attempt. Type `/world restart` in chat to go again. Completed times are saved locally in `%USERPROFILE%\AppData\LocalLow\Shockfront\NuclearOption\TunnelGP\race-results.csv`.

**Practice.** After a crash, open the map and select **Underground Start and Pit**. Pick an aircraft, choose **Request** or **Buy**, then **Fly**. The Revoker returns to the runway when the approach is clear. If traffic blocks it, the Revoker spawns at the hangar. Other aircraft use a suitable hangar, revetment or pad. Dedicated servers are unsupported.

### Check the download

Run this in PowerShell from the download folder. Compare the output with `SHA256SUMS.txt` from the release.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Underground-GP-v0.24.1-NO-0.35.4-win64.zip'
```

For a file-by-file comparison, [FILES.sha256](FILES.sha256) lists all 68 paths as they appear in the extracted ZIP. The course loader also verifies the track file at startup.

If the map is missing, verify the game build, the two copy locations and the presence of both files in `GP22Map`. The two mission folders must come from the same package as the plugins. A startup warning in `BepInEx\LogOutput.log` can identify a mismatched build. To uninstall, close the game and remove only the three GP plugin folders and the two GP mission folders listed above. Restore your backups if needed.

### Credits

Course and event by **Revokemon**. Find [Needyboxman on YouTube](https://www.youtube.com/@needyboxman) and join the [Ground Control RTS Discord](https://discord.gg/F5DGy9ystd). The GP uses the map format pioneered by Meta’s NOCustomMaps.

Surface textures adapted from Poly Haven’s [Rock Face](https://polyhaven.com/a/rock_face) by Greg Zaal and Dario Barresi and [Concrete Wall 007](https://polyhaven.com/a/concrete_wall_007) by Charlotte Baglioni, Dario Barresi and Rico Cilliers. Both assets use [CC0](https://polyhaven.com/license).
