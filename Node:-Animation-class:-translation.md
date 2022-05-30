# Output data
This node represents a generic translation animation with all it's properties exposed.

![image](https://user-images.githubusercontent.com/48679831/171047136-32cda0fa-0cf5-45e6-8085-f0ccfcd1621b.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/171047231-f2ae4fdd-81cb-4d81-8207-8624d7c3a2bc.png)

## Properties
- Name: name of the animation class, all animations must have unique names and follow the [naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)
- Axis:
  - Axis: the axis of the animation is defined by an axis selection
  - Two points: the axis of the animation is defined by two points along the axis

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
- Offset0: starting offset along the axis
- Offset1: end offset along the axis

# Sidebar
![image](https://user-images.githubusercontent.com/48679831/171048159-f143b884-b53e-48e5-a197-1cacfe51147c.png)

## Properties
- Name: see the node properties above
- Axis: see the node properties above
- Override parent:
  - True: input socket for the respective property is enabled
  - False: input socket for the respective property is disabled