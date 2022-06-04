# Output data
This node represents a generic rotation animation with all it's properties exposed.

![image](https://user-images.githubusercontent.com/48679831/171049056-5e542452-99f0-486d-a623-2bae16d5b9ce.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/172021111-a65ba8df-2ce4-4863-a8b1-59d5c792d560.png)


## Properties
- Name: name of the animation class, all animations must have unique names and follow the [naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)
- Axis:
  - Axis: the axis of the animation is defined by an axis selection
  - Two points: the axis of the animation is defined by two points along the axis
- Angle:
  - Degrees: the rotation values are given in degrees
  - Radians: the rotation values are given in radians

## Inputs
- Parent: animation parent (only same main type)
- Source: name of the source that provides animation phase values
- Source address:
  - Clamp: clamp the animation between the min and max values
  - Mirror: mirror the animation once the phase value reaches the min or max values
  - Loop: loop the animation once the phase value reaches the min or max values
- Memory: whether or not the animation axis is defined in the memory LOD
- Axis: axis selection
- Begin: first point of the axis
- End: second point of the axis
- Min value: phase value where the animation starts playing
- Max value: phase value where the animation stops playing
- Angle0: starting angle
- Angle1: end angle

# Sidebar
![image](https://user-images.githubusercontent.com/48679831/171049366-faaedbb3-c936-4f73-8e13-f4b2feee0a80.png)

## Properties
- Name: see the node properties above
- Axis: see the node properties above
- Angle: see the node properties above
- Override parent:
  - True: input socket for the respective property is enabled
  - False: input socket for the respective property is disabled