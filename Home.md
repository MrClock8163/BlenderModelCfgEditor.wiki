# Arma 3 model config editor Blender addon

<p align="center">
    <img src="https://user-images.githubusercontent.com/48679831/174893537-f5ff49de-2058-43af-86f6-4a888ad16f82.png" width="200">
</p>

The goal of this project is to create an intuitive, node based interface to compose model.cfg files that are necessary for custom models in Arma 3.
The addon utilizes Blender's custom node tree framework, and so is written in python.

This wiki will provide info on the various functions of the nodes, their limits, and some tips on their best uses.

Set of nodes included in the addon (may not be complete depending on the time of visiting this page, more may be added in later versions).

![image](https://user-images.githubusercontent.com/48679831/171264772-55bfeea0-ddb5-43c1-9774-85030aa0caec.png)

# Table of contents
- Addon info
  - [Addon preferences](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Addon-preferences)
  - [Sidebar tools](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Sidebar-tools)
  - [Header tools](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Header-tools)
- Technicalities
  - [Naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)
  - [Validation and export](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Validation-and-export)
  - [Custom setup presets](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Custom-node-setup-presets)
  - [Custom node scripts](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Custom-node-scripts)
- Sockets
  - [Socket types](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Socket-types)
- Nodes
  - [Overview](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node)
  - Skeleton
    - [Skeleton class](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Skeleton-class)
  - Skeleton preset
    - [Skeleton class - Default](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Skeleton-class:-Default)
    - [Skeleton class - OFP2_ManSkeleton](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Skeleton-class:-OFP2_ManSkeleton)
  - Model
    - [Model class](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Model-class)
  - Model preset
    - [Model class - Default](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Model-class:-Default)
    - [Model class - copy](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Model-class:-copy)
    - [Model class - ArmaMan](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Model-class:-ArmaMan)
  - Bone
    - [Bone item](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-item)
    - [Bone list](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list)
  - Bone preset
    - [Bone list - weapon standards](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-weapon-standards)
    - [Bone list - house standards](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-house-standards)
    - [Bone list - generator](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-generator)
    - [Bone list - replace](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-replace)
    - [Bone list - symmetrize](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-symmetrize)
    - [Bone list - tank wheels](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-tank-wheels)
    - [Bone list - car wheels](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-car-wheels)
    - [Bone list - turret](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Bone-list:-turret)
  - Section
    - [Section item](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Section-item)
    - [Section list](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Section-list)
  - Animation
    - [Animation class - translation](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-translation)
    - [Animation class - translation X](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-translation-X)
    - [Animation class - translation Y](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-translation-Y)
    - [Animation class - translation Z](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-translation-Z)
    - [Animation class - rotation](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-rotation)
    - [Animation class - rotation X](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-rotation-X)
    - [Animation class - rotation Y](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-rotation-Y)
    - [Animation class - rotation Z](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-rotation-Z)
    - [Animation class - hide](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-hide)
  - Animation preset
    - [Animation class - rotate muzzle flash](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-rotate-muzzle-flash)
    - [Animation class - rotate trigger](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-rotate-trigger)
    - [Animation class - move trigger](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-move-trigger)
    - [Animation class - rotate selector](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-rotate-selector)
    - [Animation class - hide sight](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-hide-sight)
    - [Animation class - hide magazine](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-class:-hide-magazine)
    - [Animation list - hide bullets](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-hide-bullets)
    - [Animation list - rotate doors](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-rotate-doors)
    - [Animation list - move doors](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-move-doors)
    - [Animation list - hide glasses](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-hide-glasses)
    - [Animation list - tank wheels](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-tank-wheels)
    - [Animation list - car wheels](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-car-wheels)
    - [Animation list - car steering wheels](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-car-steering-wheels)
    - [Animation list - turret](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Animation-list:-turret)
  - Operator
    - [Join lists](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Join-lists)
    - [Float input](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Float-input)
    - [Float compare](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Float-compare)
    - [String input](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-String-input)
    - [Basic math](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Basic-math)
    - [Basic logic](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Basic-logic)
  - Miscellaneous
    - [Data inspector](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Data-inspector)
    - [Custom script](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Custom-script)
    - [Socket demostrative](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Socket-demostrative)