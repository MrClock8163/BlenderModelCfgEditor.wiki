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

# Export
![image](https://user-images.githubusercontent.com/48679831/172020249-340bf01a-474f-4d9e-b493-5d9e13176747.png)

## Validate setup
Runs validation on the node tree setup and reports the results in a pop-up window.

![image](https://user-images.githubusercontent.com/48679831/171966522-9af3f490-3fed-4a12-8570-0cce67933008.png)

## Directory
The directory where the model.cfg file should be created during export.
## Ignore errors
- True: export the data to model.cfg format regardless of it's faults (NOT RECOMMENDED, USE FOR DEBUGGING ONLY)
- False: only export data to model.cfg format if it passes validation
## Open file
- True: the model.cfg file is automatically opened in the default text editor after export
- False: the model.cfg file is not opened after export
## Export config
If an existing directory is set as export directory, creates model.cfg file and exports data.

# Presets
![image](https://user-images.githubusercontent.com/48679831/172020266-760af811-f465-4e8f-b496-0b14347b3878.png)

## Node setup presets
Lists all available preset both built-in and custom (visit the [custom presets](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Custom-node-setup-presets) page for more into).
## Insert preset
Inserts the selected setup preset into the node tree. An error could be raised if the preset no longer exists (eg.: the preset file was moved out of it's folder).
## New custom preset
The option is only visible if a proper custom preset folder is set in the [addon preferences](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Addon-preferences).

If the current node tree contains any nodes, the function promps the user for three necessary informations, then generates a [custom setup preset file](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Custom-node-setup-presets) in the specified directory.

![image](https://user-images.githubusercontent.com/48679831/172020480-3fc56b97-4130-435a-95d3-bd60edcf0e67.png)

The function will raise errors if:
- there are no nodes in the node tree
- there are invalid (red) connections present in the node tree
- the preset name is left blank
- the preset indentifier is left blank, or conflicts with an already existing preset

Important to note that all present nodes are included in the generated preset (always make sure there are no nodes that should not be in the saved result), and not all node settings are saved. Generally speaking, only those properties are saved that change the expected value of the node (number items in list nodes, axis type in animations, scope in animation presets etc.).



# Documentation
![image](https://user-images.githubusercontent.com/48679831/171966717-c6958f37-9d7b-4954-a0ee-3d20b8d04eb5.png)

# Open addon wiki
Opens the home page of this wiki.
# Open
Opens the wiki page related to the selected node if available. The function is enabled if only one node is selected, and documentation url is defined for the node.
