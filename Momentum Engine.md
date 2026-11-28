# Momentum Engine

Momentum adds gradual acceleration, braking, and direction changes within Minecraft's usual movement input range. Air, water, climbing, sprinting, and landing use separate control settings. Ice and sand retain more momentum, while honey increases grip.

Momentum starts disabled. Set `momentum.enabled=true` in the world's `serverconfig/stepforward-momentum.properties`, then use `/stepforward reload`. Step Assist and Momentum have independent settings.

| Setting | Default |
| --- | --- |
| `momentum.acceleration` | 0.36 |
| `momentum.braking` | 0.48 |
| `momentum.turning` | 0.32 |
| `momentum.sprint-grip` | 0.84 |
| `momentum.air-control` | 0.55 |
| `momentum.swim-control` | 0.8 |
| `momentum.climb-control` | 0.9 |
| `momentum.landing-retention` | 0.82 |

Higher acceleration, braking, and turning values respond faster. Modpacks can add blocks to the `stepforward:low_traction`, `stepforward:soft_surfaces`, and `stepforward:high_traction` block tags.

Use the [[Momentum Analyser]] to compare average speed and directional movement over the same route.
