**CAUTION: This will be activated in 1.0p7.9, current library doesn't handle this.**<br>

***
<code>setCursor(x,y,[optional]);//position text cursor on screen</code> 

***

setCursor(x,y) works only with text and position text to the coordinates x,y but has optional parameters!<br>

**Working with optional parameters:**<br>
The third parameter is the autocenter flag and is quite effective since it takes count of font scale, spacing and real size of the string, do this type of calculations outside function can be hard and complicated so I have included in the library.<br>
The complete setCursor function is:
setCursor(x,y,[NORM,SCREEN,REL_X,REL_Y,REL_XY]); The third parameter trigger autocenter in conjunction to x,y!<br>

**Center on Screen:**<br>
* _setCursor(CENTER,CENTER,SCREEN);_ This center text exact in the center of the screen
* _setCursor(x,CENTER,SCREEN);_ This center text in the Y axis but x is still arbitrary.
* _setCursor(CENTER,y,SCREEN);_ This center text in the X axis but Y is still arbitrary.
* _setCursor(x,y,SCREEN);_ Normal position, like setCursor(x,y)

**Relative Center:**<br>
In this mode DO NOT use CENTER flag or text will fall down to setCursor(CENTER,CENTER,SCREEN)!!!<br>
* _setCursor(x,y,REL_X);_ This center text in the x position, y will still arbitrary.
* _setCursor(x,y,REL_Y);_ This center text in the y position, x will still arbitrary.
* _setCursor(x,y,REL_XY);_ This center text in the x,y position.

**There's excetions on when use it?**<br>
No. The autocenter flag does his magic by tracking internal parameters but setCursors doesn't actually perform the trick, it just instruct text rendering to new parameters when text has to be printed. For this reason you can use autocenter flag even before text scaling. Of course library cannot write text that goes outside screen so take it in count.

**Note**<br>
Using the CENTER parameter will always set the autocenter to setCursor([x,CENTER],[y,CENTER],SCREEN);!!!<br>
So do like this: setCursor(CENTER,y); is the same as setCursor(CENTER,y,SCREEN);

