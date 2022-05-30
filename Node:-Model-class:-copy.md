# Output data
This node represets a copy of the parent model with all it's properties inherited.

![image](https://user-images.githubusercontent.com/48679831/170989963-28cad8da-7a9a-4497-8d1a-9f7caa18ad58.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/170990039-244665b2-8deb-40de-ad27-e6d6dd30f3e5.png)

## Properties
- Name: name of the model class copy, all models must have unique names and follow the [naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)

## Inputs
- Parent: parent model to copy

# Sidebar
![image](https://user-images.githubusercontent.com/48679831/170990323-99c5127d-7d64-4511-b8ea-1c1807ac0a3d.png)

## Properties
- Export:
  - True: export class (if the node is connected to the other node, it is automatically true)
  - False: ignore class during export (if set to false, all output connections of the node are removed)
- Name: see the node properties above