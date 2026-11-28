# Kinetic Energy

Kinetic Energy, measured in KE, is an optional world setting. Enable it in `serverconfig/stepforward-energy.properties` and run `/stepforward reload`. Use `/stepforward energy` to inspect your balance.

The server awards energy from actual displacement. Sprinting, climbing, swimming, and stepping up while moving can increase the award. The rate is capped and the movement window discounts repeated back-and-forth movement. Teleportation clears the current sample. An activated ability pauses generation for its duration and a short recovery period.

| Setting | Default |
| --- | --- |
| `enabled` | `false` |
| `allow-unequipped-generation` | `true` |
| `capacity` | 100 KE |
| `emergency-reserve` | 8 KE |
| `energy-per-block` | 1.5 |
| `generation-limit-per-second` | 6 KE |
| `passive-regeneration-per-second` | 0 KE |
| `death-retention` | 0.5 |

Emergency Braking can spend from the reserve. Other abilities and charging a Kinetic Core use the amount above that reserve. If equipment is required for generation, modpacks can extend the `stepforward:energy_generation_equipment` item tag. Basic Step Assist is free.

Use the [[Kinetic Charger]] to move available KE into a portable 50 KE core.
