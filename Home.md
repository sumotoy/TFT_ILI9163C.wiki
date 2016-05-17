**Introducing TFT_ILI9163C**<br>
The ILI9163C chip it's an useful chip, it has a max resolution of 132x162 and 262.000 colors, it has been developed for toys, cellular phones and so on. It has internal frame buffer so your processor doesn't need to use RAM for it.
Many chinese vendor sell it with a TFT of 128x128 and internal regulator for very cheap and together it's 2 wire SPI (plus a RS line) it's really useful for small projects!<br>
When I got the first display years ago they selled as PCAxxx compatible but this was true only for pins since ILI chip needs completely different library, at the time someone driving it with ST7735 library but even this is wrong!<br>
I wroted this library by following the datasheet and included any possible command that will help you to create easily interfaces at any rotation with many CPU's!<br>
Since this chip handle has max 132x162 chinese vendors sell it with configurations that are not compatible with the same library, this because the TFT of 128x128 has been mounted with 'offset'.<br>
I have collected the following displays:
*  - 1.44' RED PCB V1.1 black pin (the oldest one)
*  - 1.44' RED PCB V1.1 yellow pin (the new one spreading now)
*  - 1.44' BLACK PCB
*  - 1.44' BLUE PCB
*  - 1.44' RED PCB V2.1

**Caution! Some fakes found**<br>
It's crazy but true! I got a couple of supercheap display (around 1 dollar) that are 99% clone of the ILI9163C, this chip it's builded in the flexy-pcb of the display itself so it's almost impossible identify it but it respond correctly to almost all commands (apart some init one that seems ignored). Apart that it looks functional and it simply works but partial mode is not useable<br>

**Limitations (caused by Hardware and Bugs of the ILI9163C)**<br>

This chip has been designed for battery operation, it has sleep and idle commands, but display backlight has to be controlled externally, when sleep or idle the display backlight will be completely white so you need to turn off the backlight or it will consume a lot.
The scroll function it's only vertical and it's not affected from the Mactrl register so it's vertical even in rotation mode, see scheme here:
*  rotation 0: vertical (bottom to top)
*  rotation 1: horizontal (right to left)
*  rotation 2: vertical (top to bottom)
*  rotation 4: horizontal (left to right)


