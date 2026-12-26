# Underground GP

**Nuclear Option 0.35.4 · Windows x64 · GP v0.25.0**

> This project is an unofficial community modification and is not affiliated with, sponsored by, or endorsed by Shockfront Studios Pty Ltd. Original Nuclear Option assets, vehicle designs, audio, and code are Copyright Shockfront Studios Pty Ltd 2026. All rights reserved.
>
> Nuclear Option and Shockfront Studios are trademarks or registered trademarks of Shockfront Studios Pty Ltd. All other trademarks and copyrights belong to their respective owners. [Nuclear Option EULA, section 5](https://store.steampowered.com/eula/2168680_eula_0)

![A Revoker on the grid as five lights turn green above the open tunnel gate](start.jpg)

Three laps through the mountain. Get the Revoker airborne, tuck the gear away and follow the blue lights through the fans, the vertical section and three maze gates. In Action, a single kill can cost you the win.

[Download v0.25.0](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.25.0) · [Install](#install) · [Race rules](#fly-a-lap) · [Ground Control RTS](https://discord.gg/F5DGy9ystd)

**Most pilots** need the full GP package. **Workshop subscribers** need Workshop Support. Choose one of the two playable ZIPs under Assets. GitHub’s automatic source archives only contain the project page and checksums.

## Choose a mission

| Mission | How to fly |
| --- | --- |
| **Underground GP - Solo Speedrun** | Beat the clock. Three laps in an unarmed FS-12 Revoker. Time starts on green. Crash? Restart. |
| **Underground GP - Multiplayer Practice** | Learn the track with up to 8 pilots. No timer. Respawn in any available aircraft at your original runway slot. If blocked, retry Fly. |
| **Underground GP - Multiplayer Grand Prix** | Race up to 8 unarmed Revokers over three laps. Fastest total time wins. No respawns. F7 ready. F8 standings. |
| **Underground GP - Multiplayer Action** | Three laps. Up to 8 Revokers. Weapons unlock at CP01. Every kill adds 10 seconds to your time, friend or foe. No respawns. F7 ready. F8 standings. |

## Install

Every pilot and the player hosting the lobby need a licensed copy of Nuclear Option, build `11f64f2adfb3`, and [BepInEx 5.4.23.4 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.4). Check `build-hash.txt` next to `NuclearOption.exe`. Install BepInEx once, start the game and close it. The GP map loader is included. No music mod, Ground Control mod or separate map loader is needed.

1. Close the game. Back up earlier GP plugins and mission folders outside the game and profile. Also set aside the old `NOCustomMaps\maps\tunnel-run-course-v017.nomap` if present. If upgrading from v0.24.1, move both old Tunnel GP v0.24 missions out of the Missions folder. Keep other mods and maps intact.
2. **Choose one download** from the [release page](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases). For a manual install, get `Underground-GP-v0.25.0-NO-0.35.4-win64.zip`. For Workshop, get `Underground-GP-v0.25.0-Workshop-Support-win64.zip` and subscribe to the missions you want. Installing both mission copies can create duplicate menu entries.
3. **Both ZIPs** — in Steam, select **Nuclear Option → Manage → Browse local files**. Extract the ZIP separately and copy all four folders from `Nuclear Option\BepInEx\plugins` to the game's `BepInEx\plugins`. Keep `GP22Map`, `TunnelGPWorld`, `TunnelGPRace` and `UndergroundGPAction` together, including all their data. The last plugin runs both multiplayer races.
4. **Full ZIP only** — paste `%USERPROFILE%\AppData\LocalLow\Shockfront\NuclearOption\Missions` into File Explorer. Create the final `Missions` folder if needed. Copy the four complete mission folders from the matching path inside the ZIP. Each contains a mission JSON and `meta.json`.
5. Launch Nuclear Option. Open **Singleplayer** for Solo or host a lobby for a multiplayer mission. All pilots need the same GP build. In a multiplayer race, check that each pilot sees the gate and standings.

## Fly a lap

In the three timed missions, start your engine and hold position until green. Your first START crossing opens lap one. Follow the next gate shown on your HUD. Fly through **14 checkpoints in order**, then cross START again. Repeat for three laps. A pause does not stop the Solo clock.

`START → CP01–CP08 → MAZE1 → CP09 → MAZE2 → MAZE3 → CP10 → CP11 → START`

**Solo.** Type `/world restart` in chat after a crash or to try again. A completed run saves locally in `%USERPROFILE%\AppData\LocalLow\Shockfront\NuclearOption\TunnelGP\race-results.csv`.

**Practice.** You start in a Revoker. The gate stays open. After a crash, open the map and select **Underground Start and Pit → Select Aircraft**. Choose an available model, select **Request** or **Buy** with mission funds, then **Fly**. You return to your original runway slot in every aircraft. If traffic or debris blocks your slot, wait and select **Fly** again. There is no hangar fallback.

**Both MP races.** Join the grid. Press **F7** or enter `/gpready`. Once at least two pilots are present and everyone is ready, the countdown starts. The host can start the current grid with `/gpstart`. **F8** toggles the standings. Stay on your mark until green. Get through START and CP01 promptly. Launch limits are 32 s to START and 65 s to CP01, shortened to 12 s and 16 s after each first crossing if earlier. The heat ends once all pilots finish or retire, or 3 minutes after the first pilot physically finishes. A finisher gives the mission a victory. If everyone retires, the mission ends in defeat.

**Action.** Two sides of four pilots, individual times. You carry 150 cannon rounds, 2 IRM-S2 and 2 AGM-68. You can fire after your first CP01. Each game-credited kill of another racing pilot adds 10 s to your total, including a teammate. Self-losses, assists and duplicate notifications do not count. A shot already in flight can count until the heat ends. Best laps stay unadjusted. An 11:00 finish with two kills ranks behind a clean 11:15.

In the MP races, the host saves local standings in `BepInEx\GPAction\Results\last-result.json` and a timestamped file. `elapsedMs` already includes `penaltyMs`. These files contain display names. They have no SteamID field or Discord connection. This package is for player-hosted lobbies.

## Verify your download

Compare your ZIP with [SHA256SUMS.txt](SHA256SUMS.txt). The full package has [73 files](FILES.sha256). Workshop Support contains [65 files](SUPPORT.sha256). To check a ZIP in PowerShell, open its download folder and run the following command.

~~~powershell
Get-FileHash -Algorithm SHA256 -Path ".\Underground-GP-v0.25.0-*.zip"
~~~

## Help

Missing map or menus? Check the game build, `GP22Map\Underground-GP.nomap`, the four plugin folders and `BepInEx\LogOutput.log`. Workshop missions require the matching support files. Check your download against `SHA256SUMS.txt` on the release page. Keep earlier GP versions separate.

To uninstall, close the game, unsubscribe from the GP missions if applicable, and move only the four listed plugins and any matching manual mission folders out of the installation. Restore earlier backups as needed.

## Credits

Course and event by **Revokemon**, with AI assistance. [Needyboxman](https://www.youtube.com/@needyboxman) · [Ground Control RTS Discord](https://discord.gg/F5DGy9ystd). The course uses the map format pioneered by Meta's NOCustomMaps.

Textures adapted from Poly Haven's [Rock Face](https://polyhaven.com/a/rock_face) by Greg Zaal and Dario Barresi, and [Concrete Wall 007](https://polyhaven.com/a/concrete_wall_007) by Charlotte Baglioni, Dario Barresi and Rico Cilliers. Both are [CC0](https://polyhaven.com/license).
