# Tools
![image](https://user-images.githubusercontent.com/48679831/171966070-6ff3b397-396b-49a1-a42c-b632d24197ca.png)

## Bones from model
This function allows to quickly generate bone item nodes from the selected vertex groups of the selected mesh.

![image](https://user-images.githubusercontent.com/48679831/171966272-501a7aee-3900-4702-b69e-800b6a517fc6.png)
![image](https://user-images.githubusercontent.com/48679831/171966319-035dd696-d2f6-4534-9c45-0814abd79756.png)

## Sections from model
This functions allows to quickly generate section lists from the selected vertex groups of the selected mesh.

![image](https://user-images.githubusercontent.com/48679831/171966435-81595d19-e003-4592-a754-e13c3781d2b4.png)
![image](https://user-images.githubusercontent.com/48679831/171966449-55dde2a2-6d36-4d1a-973e-38560ec21015.png)

## Inspect data
This function is used in conjunction with the data inspector nodes. Visit the [Data inspector node](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Data-inspector) page for more info on them.

When executed, this function executes the active data inspector nodes present in the node tree. They allow users to preview the output data of various nodes of the setup without validation taking place, therefor helping debugging if needed. The inspected data is printed out to the system console.

# Import
![image](https://user-images.githubusercontent.com/48679831/180662272-89af1934-bb1d-4f24-8c60-a578f30fef98.png)

The contents of the panel are only enabled if the Arma 3 Tools installation folder is set in the [addon preferences](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Addon-preferences).

Visit the [import](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Import) page for more information on the import process.

## Detect presets:
- Skeletons: try to detect simple preset skeleton classes (Default, OFP2_ManSkeleton)
- Models: try to detect simple preset model classes (Default, ArmaMan, copy class)

## Links
- None: none of the links are created
- Only essentials: only the essential links (parenting, unique values etc.) are created, connections to list nodes are omitted
- All: all the links are created

## Data:
- Only skeletons
- Skeletons and models
- All

## Expressions: simple mathematical expressions are supported for four floating point values of animations
- Evaluate: try to evaluate all the expressions and directly import the resulting value (default value is 0 for when the evaluation fails)
- Preserve: create [Simple expression](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Simple-expression) nodes for all values (even simple float values)
- Auto: evaluate simple floating point values, and only preserve actual expressions in nodes

## Import config
Opens file browser dialog, and starts the importing process on the selected file.

# Export
![image](https://user-images.githubusercontent.com/48679831/180068211-fcd79f8b-aa6c-4bf0-b4cc-8754b9204a21.png)

## Validate setup
Runs validation on the node tree setup and reports the results in a pop-up window.

![image](https://user-images.githubusercontent.com/48679831/171966522-9af3f490-3fed-4a12-8570-0cce67933008.png)

## Directory
The directory where the model.cfg file should be created during export. (The property is red when not set)
## Ignore errors (The label turns red when the setting is On)
- On: export the data to model.cfg format regardless of it's faults (NOT RECOMMENDED, USE FOR DEBUGGING ONLY)
- Off: only export data to model.cfg format if it passes validation
## Open file
- On: the model.cfg file is automatically opened in the default text editor after export
- Off: the model.cfg file is not opened after export
## Export config
If an existing directory is set as export directory, creates model.cfg file and exports data.

# Presets
![image](https://user-images.githubusercontent.com/48679831/179423466-aa5835c7-4092-40e1-9169-cf89f43715e7.png)

## Node setup presets
Lists all available presets both built-in and custom (visit the [presets](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node-setup-presets) page for more into).

Built-in presets are indicated by the ![box collection](https://user-images.githubusercontent.com/48679831/172072739-f7aa65da-79a9-46c6-b32c-87f812fe71e7.png) icon, while custom presets are indicated by ![folder icon](https://user-images.githubusercontent.com/48679831/172072780-8074e46e-dcf3-40c5-9a72-18a1e1322c4f.png).

The description field of the selected item is also displayed at the bottom of the section.

## Insert preset
Inserts the selected setup preset into the node tree. An error could be raised if the preset no longer exists (eg.: the preset file was moved out of it's folder).
## Load/Reload presets
This function serves as a means to forcefully clear the list and reload the presets. This action is automatically done during certain operations (e.g.: before trying to insert a preset, setting a custom preset folder in the [addon preferences](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Addon-preferences) etc.), but it may need to be triggered manually on some occasions (e.g.: when first loading the addon, when a preset file was manually moved into, or removed from the preset folder etc.).

## New custom preset
The option is only enabled, if a proper custom preset folder is set in the [addon preferences](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Addon-preferences).

If the current node tree contains any nodes, the function promps the user for three necessary informations, then generates a [custom setup preset file](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Custom-node-setup-presets) in the specified directory.

![image](https://user-images.githubusercontent.com/48679831/174848010-421da085-23c0-4cae-812c-f7a6db8f58e2.png)

The function will raise errors if:
- there are no nodes in the node tree
- there are invalid (red) connections present in the node tree
- the preset name is left blank

The function may raise error depending on the [addon preferences](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Addon-preferences) if a file name conflict occurs.

Important to note that all present nodes are included in the generated preset (always make sure there are no nodes that should not be in the saved result), and not all node settings are saved. Generally speaking, only those properties are saved that change the expected value of the node (number of items in list nodes, axis type in animations, scope in animation presets etc.).

## Delete custom preset
Deletes preset file from the preset folder, and automatically reloads the preset list.

Important to note that only custom presets can be deleted.

# Documentation
![image](https://user-images.githubusercontent.com/48679831/171966717-c6958f37-9d7b-4954-a0ee-3d20b8d04eb5.png)

# Open addon wiki
Opens the home page of this wiki.
# Open
Opens the wiki page related to the selected node if available. The function is enabled if only one node is selected, and documentation url is defined for the node.
