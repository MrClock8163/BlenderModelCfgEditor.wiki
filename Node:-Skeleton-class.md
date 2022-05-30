# Output data
This node represents a generic skeleton class with all it's properties exposed.

![image](https://user-images.githubusercontent.com/48679831/170977132-39be4d1b-03be-4ba7-b1ce-d123f36e701c.png)


# Node
![image](https://user-images.githubusercontent.com/48679831/170973805-6f8996ed-c0fe-4010-998d-a1f9d9cc6c4d.png)

## Properties
- Name: name of the skeleton class, all skeletons must have unique names and follow the [naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)

## Inputs
- Parent: parent skeleton
- Inherit bones: skeleton to inherit bone list from (often the same as parent)
- Discrete: 
  - True: all model verticies are only affected by one bone
  - False: there are model verticies affected by multiple bones
- Bone list: list of bones of the skeleton

# Sidebar
![image](https://user-images.githubusercontent.com/48679831/170975350-40eae404-16b6-451f-9ae7-b3aeb2795b9f.png)

## Properties
- Export:
  - True: export class (if the node is connected to the other node, it is automatically true)
  - False: ignore class during export (if set to false, all output connections of the node are removed)
- Name: see the node properties above
- Override parent:
  - True: input socket for the respective property is enabled
  - False: input socket for the respective property is disabled