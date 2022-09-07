# Requisites
1. the statistics blueprint asset file from [here](https://github.com/swOOnkCS/ContractorsVRModding/raw/main/BP_sw_OnlineStatsv3.uasset)
2. An existing loadout mod or create a new loadout mod in your UE editor

# Add stats to your loadout mod
1. copy the statistics blueprint file BP_sw_OnlineStatsv3.uasset into your mods Content folder
2. you might have to restart the UE editor
3. open your loadout blueprint ([your mod name]_Loadout) and go to the "Event Graph" tab
4. add the nodes as in the following picture:
<img width="1015" alt="image" src="https://user-images.githubusercontent.com/99847369/188941535-2a05669b-1163-4291-83e7-d3f0dc94b66d.png">
make sure to link the nodes correctly (red highlighted rectangles) and also make sure to select the correct class of the stats BP in the areas with a green highlighted rectangle.