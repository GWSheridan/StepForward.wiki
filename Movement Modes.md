# Movement Modes

Use `/stepforward mode <mode>` in chat. Your choice is saved in the world with your player data. `/stepforward mode server` returns to the world default.

| Mode | Step behaviour |
| --- | --- |
| Vanilla | Uses Minecraft's normal movement and external attributes. |
| Classic | Uses a step height of up to one block with standard collision resolution. |
| Adaptive | Uses the configured height and checks landing support for added steps when edge protection is enabled. |
| Enhanced | Targets at least 1.5 blocks within the world's configured limit. |
| Precision | Targets up to one block and requires landing support for added steps. |
| Custom | Uses the world administrator's configured height and movement rules. |

Administrators can lock movement modes for a world. The maximum height limits Step Forward's contribution. Standard collision, player state, and the world's attribute policy apply in each mode.
