From version 1.0p7 you can use Icon and Image support!<br>
**IMPORTANT**: If you see this the icon/image are currently updating so please wait tomorrow when this disappear<br>
Images are packed in a file so you can fast load inside your project without going crazy with parameters.<br>
Images are converted by LCD Image Converter to 16 bit compatible with library<br>
An example? 
```
#include <SPI.h>
#include <TFT_ILI9163C.h>

#include "_images/machine.c"

#define __CS1 	10
#define __DC 	9

TFT_ILI9163C tft1 = TFT_ILI9163C(__CS1, __DC);

void setup()
{
	tft1.begin();
	tft1.drawImage(0, 0, &machine);
}

void loop()
{

}
```
Can be simplier?
Inside machine.c there's all the data needed. Now question, how to create myImage.c file?
You need **LCD Image Converter** (last beta) http://www.riuson.com/lcd-image-converter/download , my **sumotoy_picture_1.3.tmpl**, his counterpart for fonts named **sumotoy_font_2.3.tmpl**, the icon template **sumotoy_icon_1.3.tmpl** and an image.

1. Drop **sumotoy_picture_1.3.tmpl**, **sumotoy_icon_1.3.tmpl** and **sumotoy_font_2.3.tmpl** inside LCD Image Converter folder and launch application.
2. Create an image in LCD Image Converter (**file->new image**). At the prompt insert a legal name (no spaces or weird chars).
3. You should have a bogus image. Import your image with **Image->Import...** Remember to choose images not bigger than your display! Also, images uses a lot of space, prefere small one for experiments.
4. Now your image fill the screen. Go to **Options->Conversion**, on top right press **Import** button and load my preset called **sumotoy_Image.xml**, this should set everything for conversion but check if template it's loaded correctly. Press **Templates** tab and be sure image template is set to __sumotoy_picture_1.3.tmpl__ and font template to __sumotoy_font_2.3.tmpl__, if not, please correct this and save again the preset with Save As.. button!
5. With 'Show Preview' button you can have an idea of what you get. Now press **OK** button, at prompt to save changes choose 'ok'.
6. Now you are back to main screen, you only need to save your c file. To do this, choose **File->Convert...** and save your file.
7. Now put the file in _images folder.

**How to load a user images on a sketch?**
You just create an image called myImage.c in _image folder? Ok, just need to include in your sketch then use this command:<br>
<code>tft.drawImage(0,0,&myImage);</code>
  