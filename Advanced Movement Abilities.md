# Advanced Movement Abilities

Movement abilities start disabled. To try them in a world, set `enabled=true` in `serverconfig/stepforward-abilities.properties`, then reload Step Forward settings. Bind individual keys in **Options → Controls → Key Binds → Step Forward** or use `/stepforward ability <id>`.

| Ability | ID | Availability |
| --- | --- | --- |
| Kinetic Dash | `kinetic_dash` | Grounded, with room ahead |
| Sprint Boost | `sprint_boost` | Sprinting on the ground |
| Long Jump | `long_jump` | Grounded, with room ahead and overhead |
| Double Jump | `double_jump` | Airborne, with sufficient headroom |
| Air Dash | `air_dash` | Airborne, with room ahead |
| Wall Jump | `wall_jump` | Airborne within reach of a wall |
| Aqua Boost | `aqua_boost` | In water, with room in the direction of view |
| Emergency Braking | `emergency_braking` | While moving |

Double Jump, Air Dash, and Wall Jump share one activation per airtime. The server checks the player's state, collision shapes, cooldown, and configured prerequisites.

The ability file provides a section of properties for each ID. Available properties include `enabled`, `multiplayer`, `cooldown` in ticks, `strength`, `range` in blocks, `duration` in ticks, `required-item`, and `energy-cost`. Kinetic Energy costs apply when that system is enabled.
