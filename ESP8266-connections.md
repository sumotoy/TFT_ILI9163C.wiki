ESP8266 has no universal standard, many vendors create a board and put pinouts as they like to.<br>
For ESP8266 development I use well documented official boards, like **NodeMCU 0.9**
![nodemcu](https://cloud.githubusercontent.com/assets/1028096/15046616/0b981d86-12e1-11e6-81f1-020f0774ea28.png)
This one uses ESP8266-12<br>
Or **NodeMCU 1.0**<br>
![nodemcu_devkit_v1 0_pinmap](https://cloud.githubusercontent.com/assets/1028096/15046915/966321bc-12e2-11e6-9a95-b5418c0efdaf.png)
(uses ESP8266-12E)<br>
For this library I'm using Hardware SPI (HMOSI,HSCLK).<br>
You can save a pin, the RST on display side can be tied up by connecting a resistor (4K7 to 10K) to 3V3.<br>
You still need 2 pin for CS and RS(A0), any unshared pin will work (for unshared I mean, pins that doesn't have any double function or pullup/pulldown).<br>
Adafruit has it's way (notice that GPIO4/5 are inverted in schematics and rev A boards)
Here's the decoded pin map for Adafruit (btw not tested) accordly schematics:<br>
 - SDA->GPIO13(MOSI)
 - SCL->GPIO14(SCLK)<br>
For next, use any unshared,unpulled(up/down) pin
 - A0->GPIO4
 - CS->GPIO2 or GPIO5. UPDATE MAY 2016: Do NOT use GPIO16, dunno why but it stop to work!<br><br>


