# Output data
The output of this node can be virtually anything. Due to the universal input and output sockets, anything can be connected to it, and it can be connected to anything.
The only restriction is that it cannot produce skeleton or model classes (technically it can, but it will not be recognized during export).
For more information, visit the [Custom node scripts](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Custom-node-scripts) page.

# Node
![image](https://user-images.githubusercontent.com/48679831/184507392-df522de8-e45c-4d21-ab7c-c586f83ab4dc.png)

## Properties
- Script: executable python script data object (either written or opened in the Text editor workspace)
- Data:
  - Universal data (number, string, bone, animation, list, etc.)
  - Skeleton class
  - Model class
- Inputs: number of input sockets the selected script needs

## Inputs:
- Input: input sockets are universal data sockets meaning that any type of node can be connected to them