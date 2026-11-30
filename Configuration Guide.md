# Configuration Guide

The server or single-player world creates `serverconfig/stepforward.properties` inside the world save. Operators can apply valid edits with `/stepforward reload`. Connected clients receive the updated policy.

| Setting | Default | Effect |
| --- | --- | --- |
| `mode` | `adaptive` | Default movement mode. `vanilla` disables Step Assist. |
| `height` | `1.25` | Step Forward target height in blocks. |
| `max-height` | `1.25` | Limits Step Forward's contribution. Use a value from 0.6 to 3. |
| `sprinting` | `true` | Enables Step Assist while sprinting. |
| `sneaking` | `false` | Enables Step Assist while sneaking. |
| `edge-protection` | `true` | Checks support below additional step landings in applicable modes. |
| `preserve-external-height` | `true` | Preserves a higher collision step height supplied by other effects or mods. |
| `attribute-mode` | `adaptive` | Chooses how the assist combines with the vanilla step-height attribute. |
| `suppress-auto-jump` | `true` | Suppresses vanilla auto-jump while Step Assist is active. |
| `allow-player-modes` | `true` | Lets players save a movement mode for this world. |

Establish a step-height floor with `adaptive`. Use `additive` to add the difference between the target and vanilla step height to the external height. Use `capped` to keep that added assistance within the configured limit. A stronger external modifier remains effective. `independent` uses the floor in collision resolution directly and does not add an attribute modifier.

If the attribute's modifiers cannot represent the desired value, Step Forward uses the collision calculation directly. Inspect the cause with `/stepforward conflicts`.

Set `workbench.enabled=false` in the world's `serverconfig/stepforward-technology.properties` and run `/stepforward reload` to disable access to the [[Kinetic Workbench]]. The setting defaults to `true`. Installed modules keep their effects.

## World presets and technology

Operators can set the world preset to Classic, Vanilla Plus, or Technology with the /stepforward preset command. Existing explicit settings take precedence over preset defaults. The world can enable or disable access to individual stations and equipment features. [[Modpack Support]]
