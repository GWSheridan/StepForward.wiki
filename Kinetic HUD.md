# Kinetic HUD

Press **F7** in a world to open the Kinetic HUD settings. The HUD is hidden by default. Set **Show HUD** to **On**, then choose **Done** to save. The key can be changed in **Options → Controls → Key Binds → Step Forward**.

![Kinetic HUD in Survival showing 26.5 of 80 KE, Precision mode, and a Kinetic Dash cooldown](images/kinetic-hud.png)

| Reading | What it shows |
| --- | --- |
| Energy | Your current Kinetic Energy and the world's capacity, in KE. It shows **Off** when the world disables KE. |
| Movement Mode | The movement mode the server has applied to you. |
| Cooldowns | A countdown for each enabled ability that is recovering. It shows **Ready** when no cooldowns are active and **Off** when the server enables no abilities for you. |

Each player can choose one of four screen corners and a scale of 75%, 100%, 125%, or 150%. **Reduced HUD Motion** makes energy gauge changes immediate. The HUD also follows Minecraft's **Hide GUI** key.

![Kinetic HUD settings showing the four display options](images/kinetic-hud-settings.png)

Preferences are stored in `config/stepforward-hud.properties` in your Minecraft instance. See [[Accessibility Settings]] for the separate camera smoothing preference.

Open **Kinetic Effects** from the F7 screen to customise the dash, Charger, and Workbench cues. See [[Kinetic Effects]].
