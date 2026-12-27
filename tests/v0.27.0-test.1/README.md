# Underground GP · v0.27.0 Test 1

Private playtest for **Nuclear Option 0.35.4** on Windows x64, build `11f64f2adfb3`. The current public release remains [v0.25.0](https://github.com/Lazy-mon/Nuclear-Option-Underground-GP/releases/tag/v0.25.0).

Use the same test build for every pilot and the host. Pick one package for each machine, with the game closed, in a separate test copy.

| File | Use |
| --- | --- |
| `Underground-GP-v0.27.0-Test-Player.zip` | Players and lobby hosts with v0.25.0 already installed. |
| `Underground-GP-v0.27.0-Test-Dedicated.zip` | Headless hosts with the v0.25.0 dedicated server package. Keep the existing map, missions and ActionTrack.json. |
| `Underground-GP-v0.27.0-Test-Full-NO-0.35.4-win64.zip` | Complete player mod and four local missions for a clean test copy with BepInEx. |

Both small updates contain two files. Copy them from `Nuclear Option/BepInEx/plugins/UndergroundGPAction/` to the same folder of the test copy, replacing the existing DLL. Keep one copy of the plugin. The full player package follows the v0.25.0 install layout. Avoid duplicate Workshop and local missions. Restore the original copy to roll back.

## Grand Prix and Action

- **F6** selects fuel while stationary. Use the arrow keys, **F6** to apply or **F8** to cancel. Default 60%, range 10–100%. For finer adjustments use `/gpfuel 43`.
- **F7** starts your countdown. Hold position until green. **F8** toggles the standings.
- **Individual** starts your timer on your own green. **Line** uses a shared initial launch and starts each timer on the first START crossing. It takes three complete laps to finish.
- In both modes a lost aircraft or missed start queues a return to the original runway slot. A blocked slot waits. Fuel is remembered. The next attempt starts from lap one with a fresh clock. Press **F7** again to start.
- New attempts close at the first finish. Pilots already racing have up to 180 seconds left. The fastest adjusted time wins.
- Grand Prix stays unarmed. Action unlocks weapons at CP01 and adds 10 seconds per credited kill to that attempt, including friendly fire.

Hosts can select `/gpindividual`, `/gpline` or `/gpmass` on a fresh grid before changing fuel or starting. The server reads `GP_TIMING.txt` at mission start. The test default is `individual`. Use `line` for line timing or `classic` for a single-life mass start.

The map, Solo Speedrun, Practice and gate timing remain at v0.25.0. Only the two multiplayer race descriptions changed in mission data. Existing Workshop descriptions still describe Classic. Multiplayer rules live in the updated plugin.

**Validation** · Repeated offline builds, simulated race and return tests, HUD input checks and serializer checks passed. Live two-client respawn, cockpit handoff, fuel and traffic clearance still need in-game verification.
