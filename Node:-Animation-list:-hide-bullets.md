# Output data
This node generates hide animations to hide bullets in a magazine.

![image](https://user-images.githubusercontent.com/48679831/171056837-3f95555b-901c-451c-bf59-1ea0a18da1c8.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/171058384-3ded26b0-ac54-4051-a119-f07edc5ba753.png)

## Properties
- Selection: name of the bones to generate the animations for, the name should should follow the [naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)
  - Contains "%" charcter: the % will be replaced with the generated indices
  - No "%" character: the generated indices will be appended to the end of the name
- Scope:
  - Not muzzle specific: the animation affects ammo for all muzzles
  - Muzzle specific: the animation affects ammo for the specified muzzle only
- Muzzle index: index of the specific muzzle to affect
- ID length: character lenght of generated indices, shorter values will be filled up with leading zeros
- First bullet: first bullet to animate
- Last bullet: last bullet to animate

Important: the preset expects that the bullets are indexed in reverse order, meaning that the 1st bullet is not the one that would in reality go first into the chamber, but the first bullet selection to be hidden, so technically the last bullet in the magazine