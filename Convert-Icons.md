From version 1.0p7 you can use Icon and Image support!<br>
**IMPORTANT**: If you see this the icon/image are currently updating so please wait tomorrow when this disappear<br>
Icons are packed in a file so you can fast load inside your project without going crazy with parameters, are similar to Images but are smaller, b&w and packed in series of bytes so they use much less space<br>
Icons are converted by LCD Image Converter b&w series of bytes compatible with library<br><br>
Conversion use **lcd-image-converter** from **Riuson** (thanks a lot man, wonderful work) that have binaries for WIN only. For other OS its needed to build from source code by using GD.<br>
Download the last beta here: http://www.riuson.com/lcd-image-converter/download<br><br>
An example? 
```
#include <SPI.h>
#include <TFT_ILI9163C.h>

#include "_icons/world.c"

#define __CS1 	10
#define __DC 	9

TFT_ILI9163C tft1 = TFT_ILI9163C(__CS1, __DC);

void setup()
{
	tft1.begin();
	tft1.drawIcon(0, 0, &world);
}

void loop()
{

}
```
You want to convert this image:<br>
![demo](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/world.gif)<br>
1) Launch LCD Image Converter<br>
![step 1](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/comm_prog1.jpg)<br>

2) Press'New Image' and give a legal name (no spaces or weird char or starting with numbers)<br>
![step 2](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/img_icn_prog2.jpg)<br>

You get a screen like that (it uses a bogus image)<br>
![bogus](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_img_prog3.jpg)<br>

3) Select an image from your HD (take care of the size! You must resize before at dimensions that fit's in the screen!)<br>
![step 3](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/img_icn_prog4.jpg)<br>

You should have something similar....<br>
![the res](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_prog5.jpg)<br>

4) Now go to 'Options-->Conversion...'<br>
![step 4](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_prog6.jpg)<br>

5) Now the 'Conversion Window' let you choose what to do. For convenience it's time to import my **sumotoy_Icon.xml** preset, then select it. This should set everithing like the following images but not the path of the conversion template that we do at last, follow me, it's easy!<br>
![option 1](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_options1.jpg)<br>
![option 2](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_options2.jpg)<br>
![option 3](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_options3.jpg)<br>
![option 4](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_options4.jpg)<br>
![option 5](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_options5.jpg)<br>

Here we choose templates. I provided 3 different templates for Fonts,Icons and Images. The Font one remain common to all presets but the image one has to be changed.<br>
In brief, drag the 3 templates (sumotoy_icon_1.3.tmpl,sumotoy_font_2.3.tmpl,sumotoy_picture_1.3.tmpl) inside your LCD Image converter folder and choose templates as image:<br>
![option 6](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_options6.jpg)
<br>You hould press the 'Save As' button on top and save. This ensure the correct path of templates has been stored together all parameters. In future you should only change preset!<br>
Now press 'OK' if you get a save prompt, do it.<br>
![option 7](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_options7.jpg)<br>

6) Now you just need to convert your icon. This is very simple, choose 'File-->Convert..' al follow and save your converted icon in desktop or directly in the TFT_ILI9163C/_icons folder.<br>
![step 6](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/icn_prog7.jpg)<br>



Can be simplier?

**How to load a user icon in a sketch?**
You just create an image called word.c in _icons folder? Ok, just need to include in your sketch then use this command:<br>
<code>tft.drawIcon(0,0,&word);</code>
  