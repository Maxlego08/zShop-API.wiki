This page is valid for all plugins using the template developed by maxlego08 and using the loader system for itemstacks.

Here is an example of an item in a yml file: 

```yml
item:
  #You can put the item ID for versions lower than 1.13 and you can put the material name for higher versions.
  material: 3
  #The item data works only for versions lower than 1.13. 
  data: 0
  #The number of items (from 1 to 64)
  amount: 1
  lore:
    - "line"
    - "&cred line"
    - "&fwhite line"
  name: "&eMy awesome name"
  enchants:
    - PROTECTION_ENVIRONMENTAL,4
  flags:
    - HIDE_ENCHANTS
```