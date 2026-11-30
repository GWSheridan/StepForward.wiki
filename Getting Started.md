# Getting Started

Use Java 21 and Minecraft Java Edition 1.21.1. Choose the Step Forward JAR for your loader.

| Loader | Version tested for the alpha |
| --- | --- |
| NeoForge | 21.1.268 |
| Forge | 52.1.21 |
| Fabric | Fabric Loader 0.20.1 and Fabric API 0.116.18+1.21.1 |

Put the mod in the Minecraft instance's `mods` directory. For multiplayer or a shared LAN world, use the same loader and Step Forward version on the host and clients. [Source and build instructions](https://github.com/GWSheridan/StepForward) · [v0.4.13-alpha.1 downloads and SHA-256 checksums](https://github.com/GWSheridan/StepForward/releases/tag/v0.4.13-alpha.1)

Create a Survival world and walk toward an ordinary full block. Step Assist is already active under the default world policy. It works with empty armour slots and an empty inventory. There are no energy, progression, or key requirements.

The default Adaptive mode works while walking and sprinting. Sneaking uses ordinary stepping unless the administrator enables sneak assistance. See [[Movement Modes]] and [[Accessibility Settings]] for player preferences.

## Upgrading an existing world

Back up the world before switching from a development build. Close Minecraft or stop the server, replace the previous Step Forward JAR with the alpha for your current loader, then open the world. Use matching Step Forward versions on every client and the server. The alpha was tested on copies of 0.4.12-dev worlds. [[Validation]]
