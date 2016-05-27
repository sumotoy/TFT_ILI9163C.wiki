**Version 1.0p7** introduces multiple instances so it's possible use 2 or more display by just adding one cpu pin on Teensy 3.x, but other CPU needs DC separate!
You should share SCLK and MOSI pin except _CS that should have a 10K resistor for pullup_ line, connected between 3V3 and CS pin, this ensure that each display will init correct without interferences.<br>
You can use different display type in the same time!<br>
To proceed, library has a setting inside _settings/TFT_ILI9163C_settings.h.
You should comment out:<br><code>#define TFT_ILI9163C_INSTANCES</code>.<br>
In this way the library will not load single display files but load TFT_ILI9163C_ALL.h that contain multiple settings in the same time so the library instance changed into:<br>
<code>TFT_ILI9163C(display type, cs pin, dc pin, reset pin)</code>, where:
* **Display Type:** _REDPCB_NEW_(yellow pin, red pcb), _REDPCB_OLD_(black pin, red pcb, _BLACKPCB_OLD_
* **CS pin:** should be unique to each display
* **DC pin:** should be shared with all display in Teensy 3,3.1 and 3.2, The other CPU must have separate pin!
* **Reset pin:** Normally not needed, you can avoid it but pullup reset pin on display at 3v3 with 10K resistor

An example with 2 display (different types):

```
#include <SPI.h>
#include <TFT_ILI9163C.h>
#if defined(TFT_ILI9163C_INSTANCES)
#error "you should enable setting TFT_ILI9163C_INSTANCES"
#endif

#define __CS1   10
#define __CS2   15
#if defined(__MK20DX128__) || defined(__MK20DX256__)
#define __DC1	9 //should be common for 2 display
#define __DC2	9 //should be common for 2 display
#else
#define __DC1	9 
#define __DC2	6 
#endif

TFT_ILI9163C tft1 = TFT_ILI9163C(REDPCB_NEW, __CS1, __DC1);
TFT_ILI9163C tft2 = TFT_ILI9163C(REDPCB_OLD, __CS2, __DC1);


void setup() {
  tft1.begin();
  tft2.begin();
}

void loop() {
}

```
Internally the library has instance enumerator that will perform SPI initialization just for the first display automatically so there's no risk for multiple SPI initializations. Library uses SPI Transactions so it's safe use other libraries (but be sure all use SPI Transactions).

You can do the same thing in much modern way:
```
#include <SPI.h>
#include <TFT_ILI9163C.h>
#if !defined(TFT_ILI9163C_INSTANCES)
#error "you should enable in settings TFT_ILI9163C_INSTANCES!"
#endif

#define __CS1 	10
#define __CS2 	15
#if defined(__MK20DX128__) || defined(__MK20DX256__)
#define __DC1 	9 //share between all display
#define __DC2 	9 //share between all display
#else
#define __DC1 	9 
#define __DC2 	6 
#endif


TFT_ILI9163C tft[2] = { TFT_ILI9163C(REDPCB_NEW, __CS1, __DC1) ,TFT_ILI9163C(REDPCB_OLD, __CS2, __DC2) };
//using an array contain instances it's good when you want save code!

void setup()
{
  for (uint8_t i = 0; i < 2; i++) {
    tft[i].begin();
    tft[i].setRotation(2);
  }
}

void loop(){
  for (uint8_t i = 0; i < 10; i++) {
    drawVerticalVU(0,10*i + 2*i, 10, 10, random(255), 0);
    drawVerticalVU(1,10*i + 2*i, 10, 10, random(255), 0);
  }
  delay(20);
}

//here's a function that creates vertical VU's
void drawVerticalVU(uint8_t disp,uint8_t x, uint8_t y, uint8_t w, uint8_t val, uint16_t color) {
	uint8_t h = map(val, 0, 255, tft[disp].height() - y, 0);
	if (color < 1) color = tft[disp].gradient(map(val, 0, 255, 0, tft[disp].height()));
	tft[disp].fillRect(x, 0, w, h, DARK_GREY);
	if (val > 4) tft[disp].fillRect(x, h + 1, w, tft[disp].height() - (h + y + 2), color);
}

```
