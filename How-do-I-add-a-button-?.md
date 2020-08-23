# Button types:

* <a href="#NONE">NONE</a>
* <a href="#NONE_SLOT">NONE_SLOT</a>
* <a href="#BACK">BACK</a>
* HOME
* PREVIOUS
* NEXT
* ITEM
* ITEM_CONFIRM
* INVENTORY
* BUY_CONFIRM
* SELL_CONFIRM
* ADD
* REMOVE
* SET_TO_MAX
* SET_TO_MIN
* SHOW_ITEM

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
