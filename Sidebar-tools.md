# Inspect
![image](https://user-images.githubusercontent.com/48679831/170966072-c46b7623-ca39-4496-9b4d-30ec464a65d2.png)

## Inspect data
This function is used in conjunction with the data inspector nodes. Visit the [Data inspector node](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Data-inspector) page for more info on them.

When executed, this function executes the active data inspector nodes present in the node tree. They allow users to preview the output data of various nodes of the setup without validation taking place, therefor helping debugging if needed. The inspected data is printed out to the system console.

# Export
![image](https://user-images.githubusercontent.com/48679831/171643593-6b3f42c1-827f-4f2e-b1f0-04f1c8538b75.png)

## Validate setup
Runs validation on the node tree setup and reports the results in a pop-up window.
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
![image](https://user-images.githubusercontent.com/48679831/171643638-07490806-1443-42cb-be13-73a3f5ef3db1.png)

## Node setup presets
Lists all available preset both built-in and custom (visit the [custom presets](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Custom-node-setup-presets) page for more into).
## Insert preset
Inserts the selected setup preset into the node tree. An error could be raised if the preset no longer exists (eg.: the preset file was moved out of it's folder).

# Documentation
![image](https://user-images.githubusercontent.com/48679831/171643685-70a5fb35-1982-475a-b0ea-a5d512342078.png)

# Open addon wiki
Opens the home page of this wiki.
# Open
Opens the wiki page related to the selected node if available. The function is enabled if only one node is selected, and documentation url is defined for the node.
