# Button types:

* <a href="#NONE">NONE</a>
* <a href="#NONE_SLOT">NONE_SLOT</a>
* <a href="#BACK">BACK</a>
* <a href="#HOME">HOME</a>
* <a href="#PREVIOUS">PREVIOUS</a>
* <a href="#NEXT">NEXT</a>
* <a href="#ITEM">ITEM</a>
* <a href="#ITEM_CONFIRM">ITEM_CONFIRM</a>
* <a href="#INVENTORY">INVENTORY</a>
* <a href="#BUY_CONFIRM">BUY_CONFIRM</a>
* <a href="#SELL_CONFIRM">SELL_CONFIRM</a>
* <a href="#ADD">ADD</a>
* <a href="#REMOVE">REMOVE</a>
* <a href="#SET_TO_MAX">SET_TO_MAX</a>
* <a href="#SET_TO_MIN">SET_TO_MIN</a>
* <a href="#SHOW_ITEM">SHOW_ITEM</a>

##

## NONE

Description:
- This type allows you to display a single item, no interaction is possible.

Example:
```yml
example:
  item:
    material: GRASS_BLOCK
    name: "&cRandom name"
  type: NONE
  slot: 0
```

## NONE_SLOT

Description:
- The type with the same works as the NONE type but allows to display the same item on several slots, attention the type does not work in multipage.

Example:
```yml
slots:
  type: NONE_SLOT
  item:
    material: STAINED_GLASS_PANE
    data: 7
    name: "&e"
  slots:
    - 0
    - 1
    - 2
    - 3
    - 4
    - 5
    - 6
    - 7
    - 8
```

## BACK

Description:
- Returns to the previous inventory.

Example:
```yml
back:
  item:
    material: BARRIER
    name: "&cBack"
  type: BACK
  slot: 49
```

## HOME

Description:
- Returns to the main inventory.

Example:
```yml
home:
  item:
    material: BARRIER
    name: "&eHome"
  type: HOME
  slot: 49
```

## PREVIOUS

Description:
- Returns to the previous page

Example:
```yml
previous:
  item:
    material: 262
    name: "&7Previous page"
  type: PREVIOUS
  slot: 48
```

## NEXT

Description:
- Go to the next page

Example:
```yml
next:
  item:
    material: 262
    name: "&7Next page"
  type: NEXT
  slot: 50
```

## ITEM

Description:
- Allows you to sell items or commands. 
<br>Right click to sell an item.
<br>Left-click to buy an item.
<br>Click on the wheel to sell all your inventory.

Example:
```yml
1:
 item:
   material: GRASS_BLOCK
 buyPrice: 10.0
 sellPrice: 0.5
 type: ITEM
 slot: 
```

Values:
- ``sellPrice`` Selling price of the item, put 0 to not put the item for sale. By default the value is 0.
- ``buyPrice`` Buying price of the item, put 0 to not buy the item. By default the value is 0.
- ``maxStack`` Allows you to define the maximum number of items that can be bought or sold at the same time. To be used for items such as potions, armor or other. The default value is 64.
- ``giveItem`` Allows you to enable or disable giving the item away at the time of purchase. By default the value is in true.
- ``lore`` Allows to display a different lore than the one defined in the config.yml file.
- ``buyCommands`` Enables you to run a purchase order list during purchasing.
- ``sellCommands`` Enables you to run a purchase order list during sale.

## ITEM_CONFIRM

Description:
- Same type as ITEM but here you can only buy the item with a confirmation inventory.

Example: 
```yml
20:
  item:
    material: HAY_BLOCK
    name: "&eConfirm item"
  buyPrice: 15.0
  type: ITEM_CONFIRM
  giveItem: false
  lore:
    - "&f> &2Buying price&7: &a%buyPrice%%currency%"
    - ""
    - "&f> &7Click to buy and confirm"
  buyCommands:
    - "bc %player% just buy %amount% %item% for %price%%currency%"
  slot: 22
```