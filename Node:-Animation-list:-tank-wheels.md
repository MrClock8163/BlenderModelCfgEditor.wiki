# Output data
This node generates a list of animations for the rotation and damping of tank wheels.
The node is best used in conjunction with the [Bone list - tank wheels](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-tank-wheels) node
The rotation animations expect the wheel axes to be names as `wheel_X_Y_axis`, where `X` is the side index (1: left, 2: right), and `Y` is the wheel index (fix wheels come first, then the suspended ones).

![image](https://user-images.githubusercontent.com/48679831/171835069-cfed67fe-aef4-489f-8764-c1ef9afa8953.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/171835621-116187a2-b31b-433e-87b1-717b86dc77be.png)

## Properties
- Fixed: number of wheels that will only have spin animation, and no damping (e.g.: sprockets)
- Suspended: number of wheels that will have damping
- Compress: maximal compression of the damper from the starting position (i.e.: how much the wheels can move "up" when encountering an obstacle)
- Expand: maximal expansion of the damper from the starting position (i.e.: how much the wheels can move "down" when not completely loaded)