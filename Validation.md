# Validation

## 0.4.13-alpha.1

The three release JARs were tested with Java 21 and Minecraft 1.21.1. Each run used an isolated client and a loopback dedicated server with matching copies of the release JAR. The SHA-256 manifest identifies the tested files. [Release and checksums](https://github.com/GWSheridan/StepForward/releases/tag/v0.4.13-alpha.1)

| Loader | Clean installation | Existing world and restart |
| --- | --- | --- |
| NeoForge 21.1.268 | Passed | Passed |
| Forge 52.1.21 | Passed | Passed |
| Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1 | Passed | Passed |

New Survival players started with an empty inventory, zero KE, and the default 1.25-block step height. They walked up a full block without jumping. The server confirmed their landing position and zero KE. The clean Fabric profile used Fabric API as its only mod dependency.

Each loader also reopened a copy of a world saved on 0.4.12-dev. The world retained its server-enforced movement policy, the player's 25 KE, a Core holding 42 KE, and 8.5 KE in the Charger buffer. Charging from the buffer brought the Core to 50 KE and left 0.5 KE in the buffer and 25 KE on the player. The new charge and remaining buffer survived a save, shutdown, and fresh client reconnect. The existing-world Fabric test installed Team Reborn Energy 4.1.0 on both sides.

## 0.3.6-dev

The Kinetic Effects playtest used fresh Minecraft 1.21.1 Survival worlds on NeoForge 21.1.268, Forge 52.1.21, and Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1. The clients checked that a normal dash, Core charge, and Workbench install each produced one cue. Insufficient KE, dash cooldown, an empty Charger, a full Core, an empty Workbench, and a duplicate module produced no cue.

The F7 settings were saved with dash volume at 30%, Charger volume at 63%, and Workbench volume at 42%. The client checked each sound's resulting playback volume. With Workbench muted and Reduced Effects enabled, a second install completed silently and a second dash played only its sound.

Empty-inventory players stepped onto a full block in all three loaders with default world settings and on the dedicated server test route. The shared suite passed all 30 tests. [GitHub Actions build](https://github.com/GWSheridan/StepForward/actions/runs/46177904137)

## 0.3.5-dev

The Kinetic HUD passed in integrated Survival worlds on NeoForge 21.1.268, Forge 52.1.21, and Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1. A fresh player stepped up a full block with an empty inventory and zero KE on each loader.

The HUD playtest checked an 80 KE capacity, a balance rising from 0 to 32.5 KE and falling to 26.5 KE after a dash, and a change from Adaptive to Precision. It verified that the server rejected a second dash during cooldown and that the countdown reached Ready. The test also used the F7 screen to save position, scale, reduced motion, and visibility, then checked the rendered gauge in each selected corner and verified that both Hide GUI and the HUD's own visibility option hid it.

The packaged dedicated servers passed the same HUD playtest and an empty-inventory first-spawn climb on all three loaders. The shared suite passed all 29 tests, including saving and reading every HUD position and scale. [GitHub Actions build](https://github.com/GWSheridan/StepForward/actions/runs/46173404640)

## 0.3.4-dev

The Ascendant Assembly Station passed the Survival crafting test on NeoForge 21.1.268, Forge 52.1.21, and Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1. The test crafted the Energy Efficiency Module and station at a crafting table, placed the station, assembled the matrix from unordered ingredients, and used it to assemble the chestplate.

The integrated tests checked the read-only preview, ingredient counts, collection when closing the menu, and real armour and toughness attributes. They verified that the equipped chestplate lowered a 6 KE ability to 4.5 KE.

Fresh Survival players stepped onto a full block with empty inventories on all three loaders in integrated worlds and on packaged dedicated servers. The dedicated runs repeated the recipe chain and verified 8 armour points, 2 toughness, and 1.25 blocks of effective step height after equipping the chestplate. [GitHub Actions build](https://github.com/GWSheridan/StepForward/actions/runs/46171169204)

## 0.3.3-dev

The Kinetic Calibration Station passed in integrated Survival worlds and on packaged dedicated servers for NeoForge 21.1.268, Forge 52.1.21, and Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1. Each test began with an empty-inventory player stepping up a full block.

The test installed a Step Height module in two pairs of Kinetic Boots at the Workbench. One pair was calibrated to +0.00 and then +0.15. The Momentum Analyser reported 1.65 blocks for that pair and 1.75 blocks for the pair at the full +0.25 bonus. Removing and reinstalling the module restored the full bonus. The integrated tests also round-tripped the calibrated item through Minecraft's save format and checked its name, wear, and unrelated attribute. [GitHub Actions build](https://github.com/GWSheridan/StepForward/actions/runs/46153164387)

## 0.3.2-dev

The Momentum Analyser passed its 60-tick Survival tests on NeoForge 21.1.268, Forge 52.1.21, and Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1. A stationary sample reported zero speed and zero directional momentum. A walking sample showed matching speed and positive Z momentum, measured the KE credited during the run, and excluded a separate 7 KE transfer. The effective step height changed from 1.25 blocks with an empty inventory to 1.50 blocks with Kinetic Boots. The test also verified the crafting recipe and cancellation when a player teleports.

Fresh Survival players walked up a full block with empty inventories on all three loaders in integrated worlds and on packaged dedicated servers. The dedicated test read a movement sample with the default disabled settings for Momentum and Kinetic Energy. [GitHub Actions build](https://github.com/GWSheridan/StepForward/actions/runs/46151667887)

## 0.3.1-dev

The Kinetic Charger passed on NeoForge 21.1.268, Forge 52.1.21, and Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1. A fresh Survival player walked up a full block on each loader in an integrated world and on a dedicated server. The integrated tests also verified the recipe, the 50 KE capacity, the reserve, and item data serialization.

Two Survival clients used the same Charger on each packaged dedicated server. The sender transferred 40.321 KE and retained the configured 8 KE reserve. The receiver's own slot stayed unchanged, and the receiver picked up the charged core. After the server restarted, the same core held 40.321 KE, and using it credited 10 KE to the receiver. [GitHub Actions build](https://github.com/GWSheridan/StepForward/actions/runs/46148867561)

## 0.3.0-dev

NeoForge 21.1.268, Forge 52.1.21, and Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1 passed the integrated Survival test with the Workbench enabled and disabled. A fresh player started with an empty inventory, zero KE, and a 1.25-block step height. The route climbed a full block, a slab and uneven terrain, then sprinted up another full block.

On all three loaders the Workbench test validated the four recipes, all three upgrades and their effects, item serialization, module returns and the reserve-aware installation charges. It also checked that duplicate installs, insufficient KE and an occupied return slot leave the player's items intact.

The packaged JARs passed the dedicated-server first-spawn test on all three loaders. Each fresh Survival client walked onto a full block with an empty inventory. The server confirmed the one-block climb. [GitHub Actions build](https://github.com/GWSheridan/StepForward/actions/runs/46146421589)

## 0.2.0-dev

The `0.2.0-dev` test matrix used Minecraft Java Edition 1.21.1 and Temurin Java 21.0.12.1.

| Loader | Version | Fresh integrated Survival world | Fresh localhost dedicated server |
| --- | --- | --- | --- |
| NeoForge | 21.1.268 | Passed | Passed |
| Forge | 52.1.21 | Passed | Passed |
| Fabric | Loader 0.20.1 and Fabric API 0.116.18+1.21.1 | Passed | Passed |

On each loader, the integrated test walked onto a full block and slab with an empty inventory, climbed another full block while sprinting, stopped at a low ceiling, and sampled camera smoothing. It also tested external modifiers, boots breaking, and a Kinetic Core charge and discharge cycle. With the energy system enabled, a new player started at zero KE, earned KE along the route, and spent 6 KE on a Kinetic Dash sent by a registered key. The test checked the cooldown and saved balance.

Each dedicated test started the packaged mod on an isolated localhost server. A fresh Survival client joined with an empty inventory, walked up a full block under the default policy, and held the same position on the client and server. These runs used the default disabled settings for Momentum, abilities, and Kinetic Energy.

The shared test suite contains 28 automated cases for policy, attribute math, camera easing, Momentum, energy accounting, and ability configuration. See [[Apotheosis Compatibility]] for the separate combined NeoForge mod matrix, and the source README for the playable test command. [GitHub Actions](https://github.com/GWSheridan/StepForward/actions)
