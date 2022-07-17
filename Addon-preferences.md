# Arma 3 Tools
![image](https://user-images.githubusercontent.com/48679831/179422856-aaaee3de-38ee-4c52-aa48-3960114b553b.png)

## Path
Path to the installation folder of the official Arma 3 Tools from steam. The path is required to be set for the import functions to work.

# Color settings
![image](https://user-images.githubusercontent.com/48679831/172020922-85f4c9a9-f865-4a61-b4e3-fb00e81d186d.png)

## Node background colors
- Enabled: newly created nodes will have their custom color property enabled and set to the color of their respective group
- Disabled: newly created nodes will not have custom colors enabled on them

The groups are as follows:
- Skeleton: skeleton nodes, skeleton preset nodes
- Bone: bone nodes, bone preset nodes
- Model: model nodes, model preset nodes
- Section: section nodes
- Animation: animation nodes, animation preset nodes
- Operator: various special nodes (eg.: join lists, inspect data etc.)

Important to note that the color settings only affect the nodes when they are created. Change to the settings here will make no change to already created nodes, and copies from already created nodes.

Default colors:

![image](https://user-images.githubusercontent.com/48679831/170973316-139cdc46-1957-4dec-bb34-9dfb091e0cbd.png)

# Validation settings
![image](https://user-images.githubusercontent.com/48679831/179422897-69f98dcd-c125-4338-ae93-eb26837c5f37.png)

## Warnings are errors
- Enabled: validation fails on errors and warnings as well
- Disabled: validation only fails on errors

This setting tells the scripts whether or not to consider warnings as data structure faults during validation.
Normally, warnings are raised for faults that - while being semantically problematic - do not result in a faulty data structure. For safety reasons it is  recommended to leave this setting checked, however one may want to export an animation with unset selection property for example, and in that case this setting can be disabled.

## Log
- System console: the validation output log is printed to the System Console
- Log file: the validation output log is printed to a model.cfg.log file in the set export directory

If the export directory is not defined, the log is printed to the system console regardless of this setting.

# Preset settings
![image](https://user-images.githubusercontent.com/48679831/174845961-93b92617-ab86-4135-ba4b-1892881ff2a8.png)

## Custom setup presets
- The setting expects a valid path to an existing folder

The folder should only have setup preset definition files. Visit the **[insert wiki page here]** for more info on them.

## Replace old
- Enabled: in case a file name conflict occurs with an already existing file during preset generation, the existing file is overwritten by the new one
- Disabled: in case of file name conflict, the preset generation is aborted

Note that due to the timestamp included in the generated file names, the probability of a file name conflict is practically zero (but the possibility cannot be ruled out).