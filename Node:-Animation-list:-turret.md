# Output data
This node generates a standard of three animations for a turret: turret rotation, gun elevation and barrel recoil.

![image](https://user-images.githubusercontent.com/48679831/173901378-ca5ca25b-ce59-4459-8b1b-270285ade1d6.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/173901424-6bed64a5-7fe5-4a0d-8f57-8446c02e4a19.png)

## Properties
- ID: identifier of the turret, this value is inserted into the generated selection and class names (can be left empty)
- Main:
  - True: the rotation and elevation classes, as well as their sources will be defaulted to `mainturret` and `maingun` respectively, so special configuration is not needed in the vehicle config
  - False: class names and source names will be generated for all animations based on the given identifier
- Recoil offset: offset value for the barrel recoil animation