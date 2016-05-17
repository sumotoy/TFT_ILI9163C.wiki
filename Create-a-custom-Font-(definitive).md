ATTENTION! Fonts are copyrighted! Remember to use FREE-LICENSED fonts and do not convert Adobe or whatever that's copyrighted!<br>
Version **1.0p7** use an updated font scheme that will be interchageable with all my library so please read this for any future font conversion!<br>
Conversion use **lcd-image-converter** from **Riuson** (thanks a lot man, wonderful work) that have binaries for WIN only. For other OS its needed to build from source codes.Download the last beta here: http://www.riuson.com/lcd-image-converter/download<br>
lcd-image-converter it's a windows application but there's sources so you can compile for UNIX or OSX by using GD.<br>
Then you need a special file I provide in the _library utility folder_, **sumotoy_font_2.2.tmpl** , put inside the lcd-image-converter folder.<br>
Last version beta of lcd-image-converter can import/export presets, i provided a preset inside _utility folder called **sumotoy_font.xml**, you can try import it (options->Conversion... the press Import button) but you still need to select Templates tab and select **sumotoy_font_2.2.tmpl** (and **sumotoy_icon_1.2.tmpl** for future use) in the Font: path (and in the Image: path for the sumotoy_icon_1.2.tmpl), then saveAs preset so it's always available! This should set all the correct settings so you can avoid a lot of passages!<br>

![screen 1](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/0.jpg)

Now we start... Launch application, click font<br>
![screen 2](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/1.jpg)

Give the font a right nime (no spaces, strange chars, do not start with a number, etc.)
![screen 3](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/2.jpg)

Now select a font...
![screen 4](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/3.jpg)

Select basic latin...
![screen 5](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/4.jpg)

Note that you can create your range by erasing the font range and double-click on any glyph on the right table, but **it's really important that you provide ALWAYS a space**, once finished your custom range press the button 'Sort' to get a right order in the array will be created.<br>

Font will be displayed, check if all font are rendered, if NOT erased from the bottom the chars that are not displayed (it will use resources for nothing)
![screen 6](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/5.jpg)
Note that selecting BIG fonts will use a lot of resources! You better choose only the chars you really need if you can!

Now click OK
![screen 7](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/6.jpg)
Before start to modify fonts (in this program you can) you need to set template first...

Go to **Options->Conversion**, select **Templates** and select the file **sumotoy_font_2.2.tmpl** as show
![screen 8](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/7.jpg)
You should also select from the preset menu '**Monocrome**'

Now go to tab **Prepare** and set as showed...
![screen 9](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/8.jpg)

Now go to tab **Matrix**, should be like this...
![screen 10](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/9.jpg)

Tab **Reordering** should be like this...
![screen 11](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/10.jpg)

Tab **Image**...
![screen 12](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/11.jpg)

...And Tab **Font**...
![screen 13](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/12.jpg)

Now **close window**, you will be asked to save. Before this you can also save the preset so it remain stored between any version of the program
![screen 14](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/13.jpg)

For saving even more data, you can go in **Font->Optimize weight..** menu
![screen 15](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/14.jpg)
Scroll the window and check if you can trim up and down some pixel, library render engine has been optimized to detect blank lines but every line occupy space so better avoid.

Finally you can save the new font file in your font directory, **file->Convert**
![screen 16](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/15.jpg)
Please NOTE, the first time you setup the program (and choosed the custom template) it's VERY IMPORTANT you first save the font, close the program and reopen font, this because the program doesn't accept the template file immediately but it load during startup!

So to save the font file for future manipulations select **file->Save as...**
![screen 1](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/16.jpg)

It's look long but remember that you DON'T need all steps for every font! This is just the setup, conversion menu has to be set once only so for successive font you just need open font, trim space and convert!

## Font Editing
The program let you easy modify glyphs by simple clicking with mouse, left(add),right(delete), You will notice that some font it's antialiased, well, during conversion the grayscale will gone but it uses the parameter inside conversion dialog (threshold). You can avoid this by editing your font manually since the threshold works only to get rid of grayscale<br>
You can also copy some glyph and paste or even add lately more glyph by clicking Menu->Change.. but you have to remember that new glyph added should have the same 'HEIGHT' of the old one, if not, select the glyph, click on menu Image->resize and adapt it to the same exact Height (width it's not important, it's handled by my library automatically), if you don't do that the glyph will be cutted or you will get unexpected bad results<br>
As I mentioned before, it's really important you have at list one space char in every font file, my library use this data when you select font, I will add an error exception in a future if you forget this but actually this create unexpected results.<br>

Want to see the result?<br>
```
/*******************************************************************************

* name: defaultFont
* family: Arial
* size: 10
* style: Normal
* --------------------------------------
* included characters:  !"#$%&'()*+,-./0123456789:;<=>?\x0040ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~°
* --------------------------------------
* antialiasing: no
* type: proportional
* encoding: latin1
* unicode bom: no
*
* data block size: 8 bit(s), uint8_t
* RLE compression enabled: no
* conversion type: Monochrome, Edge 144
* bits per pixel: 1
*
* preprocess:
*  main scan direction: top_to_bottom
*  line scan direction: forward
*  inverse: yes
* ------------------------------------------------------------------------------
* Created by a custom template of LCD-Image-Converter for .s.u.m.o.t.o.y.
* Font template version: 2.2
* Note: Font height should be fixed and all glyps must have the same height!
* ------------------------------------------------------------------------------
*******************************************************************************/

#if !defined(SUMO_FNT_LIB_defaultFont)
#define SUMO_FNT_LIB_defaultFont

#include "../_includes/sumotoy_FontDescription.h"

static const _smCharType image_data_defaultFont_0x20[3]
#if defined(_FORCE_PROGMEM__) 
 PROGMEM 
#endif  
 = { 0x00,0x00,0x00};

const tImage defaultFont_0x20 
#if defined(_FORCE_PROGMEM__)
 PROGMEM 
#endif 
 = { image_data_defaultFont_0x20,
    2, 3};//character: ' ' , height: 9, (charW,total bytes)

const tChar defaultFont_array[] = {{0x20, &defaultFont_0x20},...};

const tFont defaultFont = { 96, defaultFont_array,0,9, RLE_no };

#endif
```
***
**The 'space' char, an important note!** (optional)<br>
The library render font as sequence of bytes but the 'space' char it's an exception since _I use only it's 'width' parameter_, this speed up a bit rendering but it's also possible modify easily the space with, Space in every font it's code 0x20. Inside your font.c check for this line:<br>
```
static const _smCharType image_data_defaultFont_0x20[3]
#if defined(_FORCE_PROGMEM__) 
 PROGMEM 
#endif  
 = { 0x00,0x00,0x00};

const tImage defaultFont_0x20 
#if defined(_FORCE_PROGMEM__)
 PROGMEM 
#endif 
 = { image_data_defaultFont_0x20,
    2, 3};
```
You can modify the 'space' width by changing **2** to wharever you like!<br>Please note that ONLY space has this exception, any other char needs glyph data for render!<br>
Since the 'space' (char 0x20) it's the only char that library treat specially, it just read his 'width', we can erase useless array items, this is optional but best to learn because it save just a little space. First, we shrink the array to 1 on top:<br>
```
static const _smCharType image_data_defaultFont_0x20[1]
```
then we erase useless array items, here's result (compare with the original):
```
static const _smCharType image_data_defaultFont_0x20[1]
#if defined(_FORCE_PROGMEM__) 
 PROGMEM 
#endif  
 = { 0x00};
```
We just need to update the tImage array to reflect last changes as follow:
```
const tImage defaultFont_0x20 
#if defined(_FORCE_PROGMEM__)
 PROGMEM 
#endif 
 = { image_data_defaultFont_0x20,
    2, 1};
```
***

The new font scheme it's much better than old one, it uses PROGMEM on tiny processors and not in fast ones, also it's just one file.<br> The data organization it's better than many other font file I have seen around, it uses less resources and will be ready for RLE compression soon!