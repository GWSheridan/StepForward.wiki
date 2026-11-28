# Kinetic Workbench

The Kinetic Workbench installs removable upgrades on Kinetic Boots.

![Kinetic Workbench in Minecraft 1.21.1 with all three upgrades installed](images/kinetic-workbench.png)

1. Craft the Workbench and the module you want.
2. Open the Workbench, place a pair of Kinetic Boots in **Boots**, and put the module in **Module**.
3. Choose **Install module**. Each pair can hold one of each upgrade.
4. To remove an upgrade, use **Remove** below its icon and collect the module from **Return**. Take the current module before removing another.

| Module | Effect while the boots are worn | Installation cost when KE is enabled |
| --- | --- | ---: |
| Step Height | Adds 0.25 blocks of step height. In default Adaptive mode, the boots go from 1.5 to 1.75 blocks. | 4 KE |
| Impact Absorption | Reduces remaining fall damage by 20%. | 3 KE |
| Energy Efficiency | Reduces movement ability energy costs by 20%. A 6 KE ability costs 4.8 KE. | 5 KE |

Installation spends available player KE above the emergency reserve. With Kinetic Energy disabled, the module is the only installation cost. Removal returns the module for reuse and uses no KE.

Use the [[Kinetic Calibration Station]] to set an installed Step Height module's bonus. A newly installed module supplies the full +0.25 blocks.

## Recipes

Craft the Workbench in a 3×3 grid.

| Left | Centre | Right |
| --- | --- | --- |
| Copper Ingot | Crafting Table | Copper Ingot |
| Polished Deepslate | Kinetic Core | Polished Deepslate |
| Polished Deepslate | Polished Deepslate | Polished Deepslate |

Each module uses two Copper Ingots, Redstone Dust, an Amethyst Shard, and one part specific to the upgrade.

| Left | Centre | Right |
| --- | --- | --- |
| Empty | Copper Ingot | Empty |
| Upgrade part | Redstone Dust | Amethyst Shard |
| Empty | Copper Ingot | Empty |

Use a Piston for Step Height, a Slimeball for Impact Absorption, or a Gold Ingot for Energy Efficiency.

## World setting

Set `workbench.enabled=false` in the world's `serverconfig/stepforward-technology.properties` and run `/stepforward reload` to disable access to the station. Installed upgrades keep their effects. Every new player still gets basic Step Assist as defined by the world movement policy.
