# Dedicated Server Setup

Install Step Forward in the server's `mods` directory and in each player's Minecraft instance. Use Minecraft 1.21.1, Java 21, the same loader family, and matching Step Forward versions. Install Fabric API 0.116.18+1.21.1 on both sides for Fabric. If you use the optional Team Reborn Energy integration, install version 4.1.0 on the server and every connecting client. [[Modpack Support]]

Start the server once to create the world's `serverconfig/stepforward.properties`. Step Assist is enabled in a new world. Set `allow-player-modes=false` to enforce a common mode, then run `stepforward reload` from the server console after editing the file.

The server sends the world policy to compatible clients after login. Client accessibility settings only affect rendering. See [[Configuration Guide]] and [[Commands and Permissions]].

Stop the server and back up the world before upgrading. Replace the previous Step Forward JAR on the server and clients. [Alpha downloads and checksums](https://github.com/GWSheridan/StepForward/releases/tag/v0.4.13-alpha.1)
