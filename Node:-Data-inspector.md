# Output data
This node prints the output of the connected node to the system console enabling to inspect the raw data without validation.
The function of the node is triggered by the inspect tool of the [sidebar](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Sidebar-tools).

![image](https://user-images.githubusercontent.com/48679831/171843925-758bdc38-bce0-4dd3-92c4-f2c30b0afb0c.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/171843748-e759a409-e969-42fa-b981-0caccebca9bb.png)

## Properties
- Name: custom identifier name of the inspector output (if not set, the generated ID index is used instead)
- Active:
  - True: node gives output during inspection
  - False: node is ignored during inspection

## Inputs
- Value: any nodes to inspect data