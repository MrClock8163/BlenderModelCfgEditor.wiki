# Output data
The node generates of list of animations for wheeled vehicles. Animations include tire deflation, destruction, damping and speed rotation (steering is not included). Best used in conjunction with the [Bone list: car wheels](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-car-wheels) and [Animation list: car steering wheels](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-car-steering-wheels) preset nodes.

![image](https://user-images.githubusercontent.com/48679831/175556958-11b10391-a033-4193-bd77-57464cf76d24.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/175557080-45ac3317-eae0-4d49-ae16-149102de5bf0.png)

## Properties
- Wheels: number of wheels on one side of the vehicle
- Compression: maximal compression of the damper from the starting position (i.e.: how much the wheels can move "up" when encountering an obstacle)
- Expansion: maximal expansion of the damper from the starting position (i.e.: how much the wheels can move "down" when not completely loaded)
- Deflation: offset that defines the tire deflation movement after the tire is damaged but not yet destroyed