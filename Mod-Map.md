# Making a mod map

## Basics
A mod map represents a "level", an environment you can play Contractors in. Apart from the meshes, the objects that visually/physically make up the environment, there's a couple of things the game needs from the level to successfully run. 

## Creating a new mod map
Follow the guide [here](https://contractors.old.mod.io/guides/how-to-make-a-map-mod) to start with your basic map mod.

## What can I use in the mod map? What not?
You can basically do anything, object, sounds, effects, etc. You can add an Actor that has server-side logic to add/remove things to player character, trigger actions based on game events, etc. But you have to be aware that the map might be played in any of the basic game modes that it supports (TDM, Domination, etc.) as well as with all the different loadouts, so make sure your logic takes that into account.
The safest route is to really just focus on the environment and not interfere with the game's logic and flow.