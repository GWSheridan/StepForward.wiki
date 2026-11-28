# Commands and Permissions

| Command | Who can use it | Result |
| --- | --- | --- |
| `/stepforward`, `/stepforward status` | Players | Shows the current mode and step height. |
| `/stepforward mode <mode>` | Players, when allowed | Saves a preferred movement mode. Use `server` to follow the world default. |
| `/stepforward attributes` | Players | Shows the external and collision step heights and lists movement attribute modifiers. |
| `/stepforward compatibility` | Everyone | Lists detected Apotheosis modules and versions. |
| `/stepforward conflicts` | Players | Reports the attribute policy and whether collision fallback is active. |
| `/stepforward ability <id>` | Players | Attempts an enabled movement ability. |
| `/stepforward energy` | Players | Shows the stored KE, capacity, and reserve. |
| `/stepforward reset energy confirm` | Operator players, level 2 | Clears the issuing player's stored energy. |
| `/stepforward debug` | Operator players, level 2 | Shows compatibility, policy, and attribute diagnostics. |
| `/stepforward reload` | Operators and console, level 2 | Reloads the world settings and sends them to connected players. |
