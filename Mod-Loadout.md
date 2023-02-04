# Loadout Mod

## Basics
A loadout mod typically defines the characters, classes/armor types, weapons and gadgets that will be used in a game. While there is nothing stopping a loadout mod to interfere with map elements and game flow/state elements, it can be tricky to make sure that these changes will work in all situations, so use caution.

### Mod Data and Mod Info
Your mod folder will contain a ModData and a ModInfo file. ModData contains a link to the LoadoutPlan asset to be used (more on that later) a Display Name and a Thumbnail to use with your mod on mod.io and in the mod browser ingame.

### LoadoutPlan
The LoadoutPlan contains links to your individual loadout HolderInfo, think the original Light/Medium/Heavy classes. You can add at minimum one HolderInfo here or also multiple HolderInfo. If you have more than three, the players will have to scroll to the right in the loadout selection UI to see the remaining classes.

### HolderInfo
The HolderInfo defines a class (e.g. Light Armor in the base game) and the following configuration:
* Holster Setup: Which holsters have which selection of weapons or gadgets and which default item.
* A link to the Loadout BluePrint to be used (think "which Vest")
* Armor Value: Represents a damage percentage that will get absorbed by the vest
* Display Name: The name displayed in the loadout selection screen
* Cost: A base cost for this loadout that will be subtracted from your budget when selection a loadout
* Brush: An image that will be shown on the loadout selection screen for this loadout

### Loadout BluePrint
This is the main asset that defines how the loadout will be presented and what is where on the body.
In this BP you can find:
* If you open this BP and click on "Class Defaults" at the top, you will find a list of properties on the right:
  * Zomboy Loadout Holder
    * Movement Speed Multiplier: How much faster (>1) or slower (<1) does the character move with this loadout equipped compared to the base speed.
    * Weight: A factor that affects movement speed and maybe other physics properties.
    * Player Body Override Data: Here you can link your own BodyData assets (how the player looks), which defines the Skeletal Mesh and Physics Asset to use for PC and Mobile
* Holsters: Under the VestMesh there are a number of ZomboyHolsterPlacer objects, each of which represents a place where a weapon or gadget can be placed. It's important to check the properties on the right and make sure esp. the Holster Tag is correct and the same as used in the HolderInfo/Holster Setup or there will be errors ingame in the loadout selection screen (green icons, etc.).
  * Here you can set the holster class. In the holster class BP (e.g. PrimaryHolster) there is a list of "allowed" BP classes that can be put into this holster. If you have a gadget or weapon and you can't put it back into its holster, then you should make a copy of the existing holster class, add your weapon/gadget class there under "Interactable Classes" and select this holster class in the Holster in the loadout BP.
  * You can also add a preview mesh here that will be shown in the BP editor to help you place the holster correctly. This mesh will not be shown in-game.
* You'll also find the HolsterManager here as a component of the loadout. This is where you'll find some of the more interesting events you can use to e.g. change the interactable (weapon, gadget) that is assigned to this holster, or spawn a new interactable in this holster (ammo refresh, etc.)
