# Output data
This node can be used to create a list of symmetrical bones. It's function can be similar to the [Bone list - replace](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-replace) node

![image](https://user-images.githubusercontent.com/48679831/171045589-eff663b9-4afd-48ea-9016-a41195a819d0.png)

![image](https://user-images.githubusercontent.com/48679831/171045613-10d16a24-7cc9-41ba-903f-0ba600e0b9aa.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/171045888-53f6d9ad-c22e-40cb-b294-cb47518e6cb4.png)

## Properties
- Left: indicator string for left side
- Right: indicator string for right side

## Inputs
- Base bone list: bone list to symmetrize
  - the bones that should be symmetrical should contain a "%" character in their names which will be replaced by the side indicator strings (bones without a % sign will not be symmetrized)