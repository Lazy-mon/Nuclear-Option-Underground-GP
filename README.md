# Underground GP

**Nuclear Option 0.35.4 · Windows x64**

[Multiplayer playtest 0.27.2](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.27.2-test.1) · [Stable 0.25.0](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.25.0) · [Install](#install) · [Race rules](#fly-a-lap) · [Ground Control RTS](https://discord.gg/F5DGy9ystd)

> This project is an unofficial community modification and is not affiliated with, sponsored by, or endorsed by Shockfront Studios Pty Ltd. Original Nuclear Option assets, vehicle designs, audio, and code are Copyright Shockfront Studios Pty Ltd 2026. All rights reserved.
>
> Nuclear Option and Shockfront Studios are trademarks or registered trademarks of Shockfront Studios Pty Ltd. All other trademarks and copyrights belong to their respective owners. [Nuclear Option EULA, section 5](https://store.steampowered.com/eula/2168680_eula_0)

![A Revoker on the grid as five lights turn green above the open tunnel gate](start.jpg)

Three laps through the mountain. Get the Revoker airborne, tuck the gear away and follow the blue lights through the fans, the vertical section and three maze gates. In Action, a single kill can cost you the win.

## Choose your download

**Use the same GP build on every PC in the lobby.** Solo Speedrun, Practice and the course are identical in both versions.

| Grand Prix & Action | Start | After a crash or missed start |
| --- | --- | --- |
| [0.27.2 playtest](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.27.2-test.1) | F6 picks fuel. F7 starts your own countdown. | Return to your bay when clear. Start again from lap one. |
| [0.25.0 stable](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.25.0) | F7 marks you ready for a shared start. | One life per heat. |

### Multiplayer playtest · 0.27.2

The camera now releases the old Revoker before replacement. You can adjust fuel while parked and stay in the cockpit. Use a separate test copy.

- **[Player update](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/download/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Player.zip)** for existing pilots and lobby hosts.
- **[Dedicated update](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/download/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Dedicated.zip)** for a headless server with GP already installed.
- **[Full player package](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/download/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Full-NO-0.35.4-win64.zip)** for a clean install with all four missions.

[Update instructions, race modes and test results](tests/v0.27.2-test.1/README.md) · [Playtest checksums](tests/v0.27.2-test.1/SHA256SUMS.txt)

### Stable release · 0.25.0

**[Full GP Package](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/download/v0.25.0/Underground-GP-v0.25.0-NO-0.35.4-win64.zip)** includes the map, four plugins and all four missions. Choose this for a manual install.

**[Map & Plugins Only](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/download/v0.25.0/Underground-GP-v0.25.0-Workshop-Support-win64.zip)** includes the same map and plugins without missions. Subscribe to the missions you want on Steam Workshop.

[![Full GP Package downloads](https://img.shields.io/github/downloads/Lazy-mon/Nuclear-Option-Underground-GP/v0.25.0/Underground-GP-v0.25.0-NO-0.35.4-win64.zip?displayAssetName=false&label=Full%20GP%20Package%20downloads&color=0078AC&style=flat-square)](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.25.0) [![Map & Plugins Only downloads](https://img.shields.io/github/downloads/Lazy-mon/Nuclear-Option-Underground-GP/v0.25.0/Underground-GP-v0.25.0-Workshop-Support-win64.zip?displayAssetName=false&label=Map%20%26%20Plugins%20Only%20downloads&color=CB3D22&style=flat-square)](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.25.0)

<sub>GitHub counts ZIP downloads, including repeat downloads. Counts refresh periodically.</sub>

## Choose a mission

Steam Workshop · [Solo Speedrun](https://steamcommunity.com/sharedfiles/filedetails/?id=3863308049) · [Practice](https://steamcommunity.com/sharedfiles/filedetails/?id=3863308477) · [Grand Prix](https://steamcommunity.com/sharedfiles/filedetails/?id=3863308687) · [Action](https://steamcommunity.com/sharedfiles/filedetails/?id=3863308858)

| Mission | How to fly |
| --- | --- |
| **Underground GP - Solo Speedrun** | Beat the clock. Three laps in an unarmed FS-12 Revoker. Time starts on green. Crash? Restart. |
| **Underground GP - Multiplayer Practice** | Learn the track with up to 8 pilots. No timer. Respawn in any available aircraft at your original runway slot. If blocked, retry Fly. |
| **Underground GP - Multiplayer Grand Prix** | Race up to 8 unarmed Revokers. Fastest three-lap time wins. F8 shows standings. |
| **Underground GP - Multiplayer Action** | Three laps. Up to 8 Revokers. Weapons unlock at CP01. Every kill adds 10 seconds to your time, friend or foe. F8 shows standings. |

## Install

Every pilot and the player hosting the lobby need a licensed copy of Nuclear Option, build `11f64f2adfb3`, and [BepInEx 5.4.23.4 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.4). Check `build-hash.txt` next to `NuclearOption.exe`. Install BepInEx once, start the game and close it. The GP map loader is included. There is no need to install the Ground Control mod or a separate map loader.

**Updating an existing GP installation to 0.27.2?** Follow the [two-file update guide](tests/v0.27.2-test.1/README.md#pick-one-package-per-machine). The steps below cover a fresh player installation.

1. **Pick one [download](#choose-your-download).** Choose the full package for your version, or use **Map & Plugins Only** with Workshop missions for stable 0.25.0. Skip GitHub's automatic source archives.
2. **Install the plugins.** In Steam, select **Nuclear Option → Manage → Browse local files**. Extract the ZIP separately and copy all four folders from `Nuclear Option\BepInEx\plugins` to the game's `BepInEx\plugins`. Keep `GP22Map`, `TunnelGPWorld`, `TunnelGPRace` and `UndergroundGPAction` together, including all their data. The last plugin runs both multiplayer races.
3. **Install local missions if needed.** Skip missions you already have through the Workshop. Paste `%USERPROFILE%\AppData\LocalLow\Shockfront\NuclearOption\Missions` into File Explorer. Create the final `Missions` folder if needed. Copy the four complete mission folders from the matching path inside the ZIP. Each contains a mission JSON and `meta.json`.
4. Launch Nuclear Option. Open **Singleplayer** for Solo or host a lobby for a multiplayer mission. All pilots need the same GP build. In a multiplayer race, check that each pilot sees the gate and standings.

## Fly a lap

In the three timed missions, your first START crossing opens lap one. Follow the next gate shown on your HUD. Fly through **14 checkpoints in order**, then cross START again. Repeat for three laps. A pause does not stop the Solo clock.

`START → CP01–CP08 → MAZE1 → CP09 → MAZE2 → MAZE3 → CP10 → CP11 → START`

**Solo.** Type `/world restart` in chat after a crash or to try again. A completed run saves locally in `%USERPROFILE%\AppData\LocalLow\Shockfront\NuclearOption\TunnelGP\race-results.csv`.

**Practice.** You start in a Revoker. The gate stays open. After a crash, open the map and select **Underground Start and Pit → Select Aircraft**. Choose an available model, select **Request** or **Buy** with mission funds, then **Fly**. You return to your original runway slot in every aircraft. If traffic or debris blocks your slot, wait and select **Fly** again. There is no hangar fallback.

**Grand Prix & Action · 0.27.2 playtest.** In the default Individual mode, choose your fuel with **F6** while parked. Press **F7** and hold still until your own green. After a retry, your original bay and fuel carry over. Your timer and lap counter reset. The first finish closes new attempts and gives pilots already racing up to three minutes to finish. See the [host options](tests/v0.27.2-test.1/README.md#host-options) for Line and Classic.

**Grand Prix & Action · 0.25.0 stable.** Each pilot gets one life. Join the grid. Press **F7** or enter `/gpready`. Once at least two pilots are present and everyone is ready, the countdown starts. The host can start the current grid with `/gpstart`. **F8** toggles the standings. Stay on your mark until green. Get through START and CP01 promptly. Launch limits are 32 s to START and 65 s to CP01, shortened to 12 s and 16 s after each first crossing if earlier. The heat ends once all pilots finish or retire, or 3 minutes after the first pilot physically finishes. A finisher gives the mission a victory. If everyone retires, the mission ends in defeat.

**Action rules.** Two sides of four pilots, individual times. The default loadout includes 150 cannon rounds, 2 IRM-S2 and 2 AGM-68. You can fire after your first CP01. Each game-credited kill of another racing pilot adds 10 s to your total, including a teammate. Self-losses, assists and duplicate notifications do not count. A shot already in flight can count until the heat ends. Best laps stay unadjusted. An 11:00 finish with two kills ranks behind a clean 11:15.

## Verify your download

For the [0.27.2 playtest](tests/v0.27.2-test.1/SHA256SUMS.txt), use the checksums in the playtest folder. The [0.25.0 stable checksums](SHA256SUMS.txt) cover both stable downloads. [Full GP Package](FILES.sha256) has 73 files. [Map & Plugins Only](SUPPORT.sha256) has 65. To check a ZIP in PowerShell, open its download folder and run the following command.

~~~powershell
Get-FileHash -Algorithm SHA256 -Path ".\Underground-GP-v*.zip"
~~~

## Help

Missing map or menus? Check the game build, `GP22Map\Underground-GP.nomap`, the four plugin folders and `BepInEx\LogOutput.log`. Workshop missions require the map and all four plugins. Check your download against `SHA256SUMS.txt` on the release page. Keep earlier GP versions separate.

To uninstall, close the game, unsubscribe from the GP missions if applicable, and move only the four listed plugins and any matching manual mission folders out of the installation. Restore earlier backups as needed.

## Credits

Course and event by **Revokemon**, with AI assistance. [Needyboxman](https://www.youtube.com/@needyboxman) · [Ground Control RTS Discord](https://discord.gg/F5DGy9ystd). The course uses the map format pioneered by Meta's NOCustomMaps.

Textures adapted from Poly Haven's [Rock Face](https://polyhaven.com/a/rock_face) by Greg Zaal and Dario Barresi, and [Concrete Wall 007](https://polyhaven.com/a/concrete_wall_007) by Charlotte Baglioni, Dario Barresi and Rico Cilliers. Both are [CC0](https://polyhaven.com/license).
