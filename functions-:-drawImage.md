drawImage command will be used in all my future version of display libraries and images.c files can be interchanged between libraries.<br>
Images are packed in file created by LCD Image converter by using a custom template and settings, the result is a series of 16bit 565 color chunks, this can use a lot of space!<br>
To convert an image, this is the right page:<br>
https://github.com/sumotoy/TFT_ILI9163C/wiki/Convert-images<br>
To use an image in you sketch you first need to include it:<br>
<code>#include "_images/machine.c"</code><br>
Then simply use this command:<b>
<code>tft.drawImage(0, 0, &machine);</code><br>

**The drawImage command:**<br>

***

<code>drawImage(pos X, pos Y, &Image, SPECIAL, background threshold);</code>

***

where:<br>
* pos X: where to start draw the image in X axis (image width + pos X must less that screen width)
* pos Y: where to start draw the image in Y axis (image height + pos Y must less that screen height)
* &Image: the image (& must be present in fron name)
* SPECIAL: NONE,TRANSPARENT,REPLACE,BOTH<br>
  NONE: draw as is, background threshold ignored<br>
  TRANSPARENT: colors less than background threshold will be transparent<br>
  REPLACE: colors less than background threshold will be replaced by setBackground(color)<br>
  BOTH: colors less than background threshold will be replaced by setBackground(color), all other will be replaced by setForeground(color)<br>
* background threshold: Used to trigger the background color, from this color to 0x0000<br>
You don't need to use always all parameters, the short (default) version is:<br>
<code>drawImage(pos X, pos Y, &Image);</code>, draw image as is!<br>
NOTE: Exceed the positioning will result in nothing draw! For example, if your screen is 128x128 and your image is 120x120, set the image at <code>drawImage(30,30,&myImage);</code> will result in nothing draw because 120+30 = 130, this exceed the screen size (128).
