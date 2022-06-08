# Output data
This node can generate a list of bones. The bone names are composed of the base name specified and generated indices.

![image](https://user-images.githubusercontent.com/48679831/171041507-ea7247e0-9d4d-41fc-92b4-39dee4ddbee8.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/171042054-aa1e30d4-9922-4f85-a3cf-291ad843f0df.png)

## Properties
- Name: name of the bones to generate, the name should not conflict with already existing bones and should follow the [naming rules](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Naming-rules)
  - Contains "%" charcter: the % will be replaced with the generated indices
  - No "%" character: the generated indices will be appended to the end of the name
  - Name field can be a list of names, separated by commas (in this case, the same number of bones will be generated for all given names)
- Base bone:
  - Generate: a base bone will be generated and all procedural bones will be parented to it, only the base bone will be parented directly to the specified parent
  - Don't generate: all procedural bones will be parented to the specified parent directly
- ID length: character lenght of generated indices, shorter values will be filled up with leading zeros
- Range start: first index number
- Range end: last index number

## Inputs
- Bone parent: bone to parent the generated bones to