# Overview

Node setup presets give quick and simple way to insert frequently used basic setups into the node tree.
There are two types of preset nodes:
- Built-in: presets that are included and hard-coded into the addon
- Custom: presets that are defined in a custom directory in a specific format

# Custom presets
Custom presets are loaded from an external folder which can be specified in the [addon preferences](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Addon-preferences).

## Files
- presets are defined python .py files
- only preset files should be in the folder
- file name does not matter as long as it only contains alphanumeric characters and underscores

## Definition
Presets are defined in dictionaries callade `preset` in the preset py files. One file can only contain one preset definition.
The dictionary must have 8 keys:

### `"tag" : ''`
The tag value is used to load and identify the presets in the preset menu in the sidebar. The value should be short, contain only alphanumeric characters and underscores. This value MUST NOT BE empty.

### `"name" : ""`
The name value is what is visibly shown in the preset menu.

### `"desc" : ""`
The desc value is the description attached to the preset item in the preset menu.

### `"nodes" : []`
List of nodes to insert as part of the preset, indentified by their python class names as strings.

### `"x" : []`
List of X coordinates of nodes (recommended to be 0 for first node, and then define other nodes relative to that)

### `"y" : []`
List of Y coordinates of nodes (recommended to be 0 for first node, and then define other nodes relative to that)

### `"settings" : []`
List of settings to change on the node before (important for list nodes) creating links.
Each item in the list should be a list of three values:

`[index of node in nodes field, "name of setting to change", new value of setting]`

### `"links" : []`
List of links to create between the nodes.
Each item in the list should be a list of four values:

`[index of node with output, index of node with imput, index of output scoket, index of input socket]`

(the node indexes are referencing to the nodes field)

## Example
```
# file named sample.py

preset = {
  "tag" : 'SAMPLE',
  "name" : "Sample preset",
  "desc" : "This is a preset to showcase how to write a custom preset file",
  "nodes" : [
    "MCFG_N_Skeleton",
    "MCFG_N_Model",
    "MCFG_N_BoneList",
    "MCFG_N_Bone",
    "MCFG_N_Bone"
  ],
  "x" : [0,200,-200,-400,-400],
  "y" : [0,0,-100,-100,-220],
  "settings" : [
    [2,"boneCount",2]
  ],
  "links" : [
    [0,1,0,2],
    [2,0,0,3],
    [3,2,0,0],
    [4,2,0,1]
  ]
}
```