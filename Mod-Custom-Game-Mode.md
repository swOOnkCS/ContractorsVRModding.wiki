# Basics
A custom game mode is basically a map, custom game logic and a pre-selected loadout (optional). On the most basic level this means that you can define when a game is won and who (which team) won it. The general approach is to make Child-Blueprints of the original assets (CS_GameMode, CS_GameState, CS_Character, etc.) and then override existing functions and add your own logic.

# Requirements
At the very least you'll need:
* A mod map
* In your MapModData asset, set the Compatible Game Modes to Custom
* Make child Blueprints of CS_GameMode, CS_GameState
* While your map is loaded in the editor, on the right in the "World Settings" tab, select your own GameMode asset.
* In your GameMode asset, in the Class Defaults under Classes, select your GameState asset
* In your GameState asset, according to your game logic (points, kills, objectives, etc.), call "Finish Match" on your CS_GameMode and declare the winning team.

# Setup
There are no set requirements how you handle the flow of the game, but as a basic setup I would use:
* GameMode: This should contain information and events that are to be used during the whole lifecycle of the game. The GameMode is always accessible from all clients at all times.
  * You'll find the functions for how the game chooses a spawn for a player here and you can override it.
  * You could put general configuration of your gamemode here, like how many enemies the game will spawn, how many tickets each team gets, etc.
* GameState: Theoretically the game could go through different phases like Team A attacks, then it switches over to Team B, etc. A GameState reflects the rules, logic and information of one of those states. The current GameState is always accessible from all clients at all times.
  * Here you can add any logic that handles the flow of the current phase of the game like timers, UI, nametags, spawning of additional actors, etc.