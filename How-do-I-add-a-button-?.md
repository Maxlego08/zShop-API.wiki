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
