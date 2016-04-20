From version 1R6.3 some commands changed:

* **setAddrWindow** it's now **setArea** (functionalities are the same)
* added **setPartialArea** for partial mode (there's a demo)
* **idleMode** command erased, now included in **setMode** (see setMode)
* **sleepMode** command erased, now included in **setMode** (see setMode)
* **invertDisplay** command erased, now included in **setMode** (see setMode)
* added **setMode**(NORMAL,PARTIAL,IDLE,SLEEP,INVERT)

Since backlight it's not controlled by ILI chip, I have added a command called **useBacklight(pin)**. You need a siple circuit (a transistor and a couple of resistors, scheme will be published soon) and a free pin from CPU. Just call tft.useBacklight(5) after begin and library will take care of the backlight. You can turn off/on manually display with command **backlight(true or false)**.<br>
The setMode it's more clever than separate commands, to come out from PARTIAL,IDLE,SLEEP or INVERT just call NORMAL.