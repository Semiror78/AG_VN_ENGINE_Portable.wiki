`set_background(ID, backgroundID)` sets background on screen

`set_character(ID, CharacterID, x_pos)` sets character on screen

`clear_character(ID)` Deletes all characters on screen

*ID - in this moment happens 
* backgroundID - background**1**.png (number)
* CharacterID - Character**1**.png (number)

* Example:

```
set_background(1, 1)
set_background(2, 2)
set_character(2, 1, 200)
clear_character(3)
```