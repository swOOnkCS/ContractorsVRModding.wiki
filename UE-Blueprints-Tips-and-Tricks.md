This page should be a collection of smaller tips and tricks regarding UE Blueprints in the context of modding Contractors. Things that might make you more efficient or help you understand more of what's going on in the engine/game.
(If you add to this page please include meaningful words that people would search for and separate entries by horizontal rule/line and add a heading 3)

***
### Debugging Blueprints with the Print String node
Often times you need to figure out why something isn't working properly. When running your mod in the editor, you can use "Print String" nodes to print valuable information at certain points in your code to find out what values are at which point in the process and where your events are being processed (client vs. server).

Anywhere in your Blueprint you can add a "Print String" node and link a value to the "In String" input pin. It's best to use a "Build String" node from your value to be able to add some text before and after the value as seen in this example:

![Print String](https://github.com/swOOnkCS/ContractorsVRModding/blob/main/images/UE_Tips_PrintString.png)

The result will look similar to this in the "Play in Editor" window:

![Print String Result](https://github.com/swOOnkCS/ContractorsVRModding/blob/main/images/UE_Tips_PrintString_Result.png)

***
### 