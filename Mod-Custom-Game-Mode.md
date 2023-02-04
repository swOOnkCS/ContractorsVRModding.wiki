# Basics
A custom game mode is basically a map, custom game logic and a pre-selected loadout (optional). On the most basic level this means that you can define when a game is won and who (which team) won it.

# Requirements
At the very least you'll need:
* A mod map
* In your MapModData asset, set the Compatible Game Modes to Custom
* Make child Blueprints of CS_GameMode, CS_GameState
* While your map is loaded in the editor, on the right in the "World Settings" tab, select your own GameMode asset.
* In your GameMode asset, in the Class Defaults under Classes, select your GameState asset
* In your GameState asset, according to your game logic (points, kills, objectives, etc.), call "Finish Match" on your CS_GameMode and declare the winning team. 