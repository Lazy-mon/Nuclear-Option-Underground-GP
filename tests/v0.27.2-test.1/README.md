# Underground GP · Multiplayer playtest 0.27.2

**Nuclear Option 0.35.4 · Windows x64 · build `11f64f2adfb3`**

Grand Prix and Action let up to eight pilots race on individual clocks. This build fixes a white screen that could occur when the game replaced your Revoker. You can also change fuel without leaving the cockpit. The course, gate timing, Solo Speedrun and Practice are unchanged from [v0.25.0](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.25.0).

[Release page](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.27.2-test.1) · [ZIP checksums](SHA256SUMS.txt) · [Stable guide](../../README.md#install)

## Pick one package per machine

Use the same release on every client and the host. Replace any earlier 0.27.2 preview. Close the game or server first and back up your existing GP files outside the plugins folder.

| Download | Who needs it | Included files |
| --- | --- | --- |
| [Player update](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/download/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Player.zip) · 88 kB | Pilots and lobby hosts with GP 0.25.0, 0.27.0 or 0.27.1 | [2 files](PLAYER.sha256) |
| [Dedicated update](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/download/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Dedicated.zip) · 88 kB | Headless servers with a working GP server package | [2 files](DEDICATED.sha256) |
| [Full player package](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/download/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Full-NO-0.35.4-win64.zip) · 308 MB | New player or lobby host installation with [BepInEx 5.4.23.4 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.4) | [74 files](FULL.sha256) |

[![Player ZIP downloads](https://img.shields.io/github/downloads/Lazy-mon/Nuclear-Option-Underground-GP/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Player.zip?displayAssetName=false&label=Player%20ZIP&color=0078AC&style=flat-square)](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.27.2-test.1) [![Dedicated ZIP downloads](https://img.shields.io/github/downloads/Lazy-mon/Nuclear-Option-Underground-GP/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Dedicated.zip?displayAssetName=false&label=Dedicated%20ZIP&color=CB3D22&style=flat-square)](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.27.2-test.1) [![Full ZIP downloads](https://img.shields.io/github/downloads/Lazy-mon/Nuclear-Option-Underground-GP/v0.27.2-test.1/Underground-GP-v0.27.2-Test-Full-NO-0.35.4-win64.zip?displayAssetName=false&label=Full%20ZIP&color=0078AC&style=flat-square)](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.27.2-test.1)

<sub>ZIP download counts include repeat downloads and refresh periodically.</sub>

**Updates.** Copy the two files from `Nuclear Option\BepInEx\plugins\UndergroundGPAction` into the matching plugin folder. Replace the old DLL and keep just one copy. Keep the existing map and missions. Dedicated servers also need their existing `ActionTrack.json`. The included `GP_TIMING.txt` selects `individual`. Keep your own file if you intentionally use a different mode.

**Full package.** Follow the [manual installation steps](../../README.md#install) with the Full player ZIP above. It includes the map, four plugins and four local missions. Skip duplicate local missions if you already subscribe to them on Steam Workshop. GitHub's automatic source archives contain documentation only.

**Check the version.** Look for `Underground GP - Multiplayer Races 0.27.2` in `BepInEx\LogOutput.log`. Compare each ZIP with [SHA256SUMS.txt](SHA256SUMS.txt) if anyone has a preview with the same version number.

## Fly your first attempt

1. **F6** opens fuel selection while parked. Use the arrow keys, **F6** to apply or **F8** to cancel. Wait for the board to update. The default is 60%. For an exact value from 10 to 100%, type `/gpfuel 43`. Allow four seconds between changes.
2. **F7** starts your personal countdown in Individual. Hold still until green. Your clock starts on green. **F8** toggles the standings.
3. Cross START within 32 seconds and CP01 within 65 seconds of green. The first START crossing opens lap one. Fly all [14 checkpoints](../../README.md#fly-a-lap) in order on each of three laps.
4. **Grand Prix** uses unarmed Revokers. **Action** unlocks weapons at CP01. Each credited kill of another racer adds 10 seconds to your attempt, including friendly fire.
5. After a crash, ejection, jump start or missed start, wait for the game to return you to your original runway bay. You keep your fuel choice. The next attempt starts on lap one with a fresh clock. Press **F7** to go again.
6. Once the first pilot finishes, new attempts close. Pilots already racing have up to 180 seconds to finish. Fastest adjusted time wins.

## Host options

Choose a mode on a fresh grid before anyone changes fuel or starts. The host can use chat commands or set `GP_TIMING.txt` before loading the mission.

| Mode | Command | Start | Retries |
| --- | --- | --- | --- |
| `individual` | `/gpindividual` | Each pilot starts on their own green | Yes |
| `line` | `/gpline` | Shared first launch. Each clock starts at START | Yes |
| `classic` | `/gpmass` | Shared countdown and clock | No |

## What to check

- **CAMERA SYNC** means the server is waiting for the client to release its old camera view. If it persists, check the installed build on both sides. A brief view of dark terrain during the switch can occur.
- **BAY BLOCKED** means your runway position is occupied. The server waits for it to clear.
- **Rejoining** requires the game to recognise your previous session while the mission is still running and accepting attempts. Rejoin the same lobby on the same team before the first finish. A different pilot cannot claim the bay by copying your name.
- **Test coverage.** Eight automatic aircraft replacements passed in local game sessions with a dedicated server and a flying host. A separate local test simulated approval of a returning pilot and verified the cockpit, bay, fuel and timer in game. A full reconnect with two Steam accounts still needs testing.
- **If the screen stays white**, save the affected pilot's and host's `Player.log`, `Player-prev.log` and `BepInEx\LogOutput.log` before restarting. Note the mode, bay, attempt and last input. Keep raw logs private.

To roll back, restore your backup on every machine. [Stable release](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.25.0) · [Ground Control RTS](https://discord.gg/F5DGy9ystd) · [Needyboxman](https://www.youtube.com/@needyboxman)

By Revokemon with AI assistance. [Credits and unofficial mod notice](../../README.md)
