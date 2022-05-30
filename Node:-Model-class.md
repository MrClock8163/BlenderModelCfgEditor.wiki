# Output data
This node represents a generic model class with all it's properties exposed.

![image](https://user-images.githubusercontent.com/48679831/170986647-5357ec23-2af1-4f50-926d-9dc88cd98372.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/170986904-0f169208-8a8b-494f-9175-c779a6480997.png)

## Properties
- Name: name of the model class, all models must have unique names and follow the [naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)
## Inputs
- Parent: parent model
- Inherit sections: model to inherit section list from (often the same as parent)
- Skeleton: skeleton the model uses
- Section list: list of sections (in config aka. hiddenSelections)
- Animation list: list of animations (only exposed if a skeleton is specified, or the model is not overriding the skeleton derived from the parent)

# Sidebar
![image](https://user-images.githubusercontent.com/48679831/170987682-f7189ca6-8f8a-4ce8-85c6-9292463226e6.png)

## Properties
- Export:
  - True: export class (if the node is connected to the other node, it is automatically true)
  - False: ignore class during export (if set to false, all output connections of the node are removed)
- Name: see the node properties above
- Override parent:
  - True: input socket for the respective property is enabled
  - False: input socket for the respective property is disabled
- Inherit from parent:
  - True: inherit values for the respective socket and append new values
  - False: define entirely new values regardless of the parent