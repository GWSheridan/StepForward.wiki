# Dedicated Server Setup

Install Step Forward in the server's `mods` directory and in each player's Minecraft instance. Use Minecraft 1.21.1, Java 21, the same loader family, and matching Step Forward versions. Install the Minecraft 1.21.1 Fabric API on both sides for Fabric.

Start the server once to create the world's `serverconfig/stepforward.properties`. Step Assist is enabled in a new world. Set `allow-player-modes=false` to enforce a common mode, then run `stepforward reload` from the server console after editing the file.

The server sends the world policy to compatible clients after login. Client accessibility settings only affect rendering. See [[Configuration Guide]] and [[Commands and Permissions]].
