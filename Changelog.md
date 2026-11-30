# Changelog

## 0.4.13-alpha.1

First public Minecraft Java Edition 1.21.1 alpha for NeoForge, Forge, and Fabric. [Downloads, checksums, and release notes](https://github.com/GWSheridan/StepForward/releases/tag/v0.4.13-alpha.1)

- Adds datapack-controlled Assembly Station recipes, ingredient tags, and Workbench upgrades since the previous documented development build.
- Adds Classic, Vanilla Plus, and Technology world presets. Explicit overrides keep precedence when the preset changes.
- Adds the read-only Developer API and Momentum surface hook, with optional NeoForge KubeJS support.
- Adds optional JEI, REI, EMI, CraftTweaker, FTB Quests, Curios, Accessories, and Trinkets support where available. [[Modpack Support]]
- Adds opt-in external Charger power on all three loaders. Fabric uses Team Reborn Energy.
- Packages the CC0 sound credits with the mod. [[Kinetic Effects]]

## 0.3.6-dev

- Added confirmation sounds and visuals for Kinetic Dash, charging a Core, and installing a Workbench module.
- Added per-effect volume, mute, and Reduced Effects controls under F7.

## 0.3.5-dev

- Added the optional Kinetic HUD with live KE, movement mode, and ability cooldowns.
- Added F7 settings for visibility, corner, scale, and reduced HUD motion.

## 0.3.4-dev

- Added the Ascendant Assembly Station with craftable Ascendant Matrices and Ascendant Chestplates.
- The Ascendant Chestplate reduces movement ability costs by 25% while worn.

## 0.3.3-dev

- Added the Kinetic Calibration Station and its animated ImageGen textures.
- Each pair of Kinetic Boots can save an installed Step Height module's bonus from +0.00 to +0.25 blocks.

## 0.3.2-dev

- Added the Momentum Analyser with three-second samples of average speed, directional momentum, generated KE, and effective step height.
- Added its crafting recipe and animated ImageGen textures.

## 0.3.1-dev

- Added the Kinetic Charger. It transfers available player KE into a Kinetic Core while preserving the emergency reserve.
- Added a charge meter, synchronized private input slots, and an animated ImageGen block texture.

## 0.3.0-dev

- Added the Kinetic Workbench and craftable Step Height, Impact Absorption, and Energy Efficiency modules for Kinetic Boots.
- Modules can be removed and reused. Installation spends available KE in worlds with Kinetic Energy enabled.
- Added a server setting to enable or disable Workbench access.

## 0.2.1-dev

- Updated the worn Kinetic Boots texture with sharper metal panelling and a cyan ankle band.

## 0.2.0-dev

- Added optional Momentum with separate control in air, water, on climbs, and while sprinting.
- Added eight configurable movement abilities with server-side collision, cooldown, and equipment checks.
- Added optional Kinetic Energy generation, reserves, saved balances, and ability costs.
- Added Kinetic Boots and a portable Kinetic Core with craftable recipes.
- Added a repeatable Survival playtest and Minecraft 1.21.1 dedicated server checks.

## 0.1.0-dev

- Added automatic Step Assist from first spawn and first-person camera smoothing.
- Added saved world movement preferences, server policy synchronisation, and attribute diagnostics.
- Set up Java 21 game builds for NeoForge, Forge, and Fabric.
