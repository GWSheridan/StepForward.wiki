# Kinetic Charger

The Kinetic Charger transfers your stored Kinetic Energy into a Kinetic Core. One core can hold up to 50 KE. The charge travels with the core when you carry it, give it to another player, or save and reload the world.

![The Kinetic Charger menu with a partially charged core](images/kinetic-charger.png)

1. Place the Charger and open it.
2. Insert a Kinetic Core in the left slot.
3. Choose **Charge core**. The menu shows the amount the Charger can transfer with your current balance.
4. Collect the core. Hold it and use it while standing to return up to 10 KE to your player balance at a time.

The Charger uses only the KE you have available above your world's emergency reserve. It stops at the core's capacity. Each player using the same Charger has a private input slot. Closing the menu returns the core.

The Charger requires Kinetic Energy to be enabled in the world's `serverconfig/stepforward-energy.properties`. See [[Kinetic Energy]] for the world settings.

## Recipe

| Left | Centre | Right |
| --- | --- | --- |
| Copper Ingot | Block of Redstone | Copper Ingot |
| Polished Deepslate | Amethyst Shard | Polished Deepslate |
| Polished Deepslate | Polished Deepslate | Polished Deepslate |

The recipe book unlocks when you obtain a Kinetic Core.

## Optional external power

Pack authors can enable an external input buffer in the world configuration. Choose **Use external** to fill a Core from that buffer while preserving your player KE. NeoForge and Forge accept Forge Energy. Fabric uses Team Reborn Energy when the API is installed on both the server and clients. [[Modpack Support]]
