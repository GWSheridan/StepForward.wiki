# Automatic Step Assist

Step Assist increases the vertical range Minecraft considers while resolving horizontal movement against a collision. It follows the shape of the terrain, including partial blocks, and checks headroom along the path. Adaptive mode checks for a supporting surface when it adds enough height to reach a new landing.

Step Assist is active as soon as the player can walk under the default world policy. Swimming, climbing, sleeping, riding, spectator mode, and flight use their ordinary movement rules.

The first-person camera eases upward after a successful step. The player's collision position stays on the surface throughout the effect. Vanilla auto-jump is suppressed while Step Assist is active under the default policy. Switching to Vanilla mode restores the player's vanilla auto-jump preference.

The default attribute policy treats the configured height as a minimum. If equipment, an effect, or another mod supplies a higher effective step height, that bonus still applies. See [[Configuration Guide]] for the attribute policies.
