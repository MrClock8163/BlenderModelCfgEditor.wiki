# Output data
This node represents a generic hide animation with all it's properties exposed.

![image](https://user-images.githubusercontent.com/48679831/171051205-1a9fcc5d-a81d-4ec2-831a-03941be3aeeb.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/171051259-6284450b-ceba-4547-82e4-a2ddc66b7ea4.png)

## Properties
- Name: name of the animation class, all animations must have unique names and follow the [naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)

## Inputs
- Parent: animation parent (only same main type)
- Source: name of the source that provides animation phase values
- Source address:
  - Clamp: clamp the animation between the min and max values
  - Mirror: mirror the animation once the phase value reaches the min or max values
  - Loop: loop the animation once the phase value reaches the min or max values
- Min value: phase value where the animation starts playing
- Max value: phase value where the animation stops playing
- Hide value: phase value to hide selection
- Unhide value: phase value to unhide selection

# Sidebar
![image](https://user-images.githubusercontent.com/48679831/171051407-15cea54f-ad14-40f3-bf18-ba1b9c521d85.png)

## Properties
- Name: see the node properties above
- Override parent:
  - True: input socket for the respective property is enabled
  - False: input socket for the respective property is disabled