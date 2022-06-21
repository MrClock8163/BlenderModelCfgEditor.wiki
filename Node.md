# Node types
Generally speaking there are two major types of nodes

## Generic
Generic nodes represent fractions of model configurations with all their properties exposed, allowing versatility. They ensure that practically any configuration that can be created manually, can be created with this addon as well.

Example: [Skeleton class](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Skeleton-class)

![image](https://user-images.githubusercontent.com/48679831/170973805-6f8996ed-c0fe-4010-998d-a1f9d9cc6c4d.png)

## Preset
Preset nodes are representing similar data as the generic nodes, but preset nodes do not have all settings exposed, or they generate a batch of data along sets of rules to replace multiple generic nodes with a single preset node. Preset nodes allow the condensation of data.

Example: [Skeleton class - OFP2_ManSkeleton](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Skeleton-class:-OFP2_ManSkeleton)

![image](https://user-images.githubusercontent.com/48679831/170977927-17130028-c599-4530-b072-8004a12370b3.png)

## Scripted
Custom scripted nodes allow to emulate the output of almost any other types of nodes if needed.

For more information, visit the [Custom scripted node](https://github.com/MrClock8163/BlenderModelCfgEditor/wiki/Node:-Custom-script) page.

![image](https://user-images.githubusercontent.com/48679831/174244768-e491cde2-68ec-424b-bfe3-82da6e49c8f6.png)

# Node categories
![image](https://user-images.githubusercontent.com/48679831/174500230-75cf5bd5-39da-4b1e-b5f2-f73929f71ff6.png)

- **Skeleton**: generic skeleton node
- **Skeleton preset**: skeleton preset nodes
- **Model**: generic model node
- **Model preset**: model preset nodes
- **Bone**: generic bone node and bone list nodes
- **Bone preset**: bone list generator and manipulator nodes
- **Section**: generic section and section list nodes
- **Animation**: generic animation and animation list nodes
- **Animation preset**: animation preset and animation list generator nodes
- **Operator**: operator nodes
- **Miscellaneous**: misc. nodes
- **Layout**: node frame