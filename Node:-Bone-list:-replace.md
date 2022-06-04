# Output data
The node can be used to search through a bone list, and replace certain name parts like a search-and-replace method in an IDE. A possible use of this node is to symmetrize a bone list by replacing the left or right side indicators.

![image](https://user-images.githubusercontent.com/48679831/171044183-25b844d4-caa8-4cc1-a00f-56640a400d46.png)

![image](https://user-images.githubusercontent.com/48679831/171044200-f924d3c6-d937-41a8-ac82-bbde29a303c4.png)

# Node
![image](https://user-images.githubusercontent.com/48679831/172021048-2e731720-2767-4d39-99a8-f393c6778fae.png)

## Properties
- Replace: string to replace in the bone names
- With: string to replace with
- Filter:
  - Full list: return the full list of bones
  - Only the changed: return only those bones that had their names changed
- Operation: (only if Filder is Full list)
  - Replace: replace the bone name strings in place
  - Copy and replace: replace the bone name strings on copied of the original bones (this way both the original bone and the bone with the changed name is returned)

## Inputs
- Bone list: bone list to operate on
