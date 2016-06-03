This page shows testings with different MCU's and display's with settings, pin explained and benchmark results.<br>
If your set do not work, please double check connections, bla, bla. I will not accept stupid questions like _I've tested your library and do not work..._, I normally testing in all conditions and combinations, sometime something is missed but here's the proof that concepts works!<br>

***


**Multi Instance mode - Arduino NANO , ILI9163C (yellow pin), ILI9163C (black pin)**<br>
For this setup I had to use an HCF4050 as level converter and following pin used:<br>

<table>
<tr><td>Display side</td><td>NANO pin (or different)</td></tr>
<tr><td>CS1</td><td>10 (trough HCF4050)</td></tr>
<tr><td>A0(1)</td><td>9 (trough HCF4050)</td></tr>
<tr><td>CS2</td><td>6 (trough HCF4050)</td></tr>
<tr><td>A0(2)</td><td>8 (trough HCF4050)</td></tr>
<tr><td>rst1</td><td>10K to +3v3</td></tr>
<tr><td>rst2</td><td>10K to +3v3</td></tr>
<tr><td>sck1</td><td>13 (sclk) (trough HCF4050)</td></tr>
<tr><td>sck2</td><td>13 (sclk) (trough HCF4050)</td></tr>
<tr><td>sda1</td><td>11 (mosi) (trough HCF4050)</td></tr>
<tr><td>sda2</td><td>11 (mosi) (trough HCF4050)</td></tr>
<tr><td>led (1 & 2)</td><td>100R to +5V</td></tr>
<tr><td>gnd</td><td>gnd</td></tr>
<tr><td>vcc</td><td>+5V</td></tr>
</table>

![nano front](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/arduino_double1.jpg)<br>
Paerdon the horrible and messy soldering, it was quickly assembled only for tests!<br>
![nano rear](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/arduino_double2.jpg)<br>
[![nano test](http://img.youtube.com/vi/02OgiAIzbkQ/0.jpg)](http://www.youtube.com/watch?v=02OgiAIzbkQ "nano setup")
{click over image for video}<br>
**benchmark_version2.ino**
<table>
<tr><td colspan="3"><b>1.0p7 - Arduino NANO, double display</b></td></tr>
<tr><td colspan="3">Code size optimization: <b>ON</b></td></tr>
<tr><td><b>Test</b></td><td>Yellow Pin (microSecs)</td><td>Black Pin (microSecs)</td></tr>
<tr><td>Screen(F)</td><td>46396</td><td>46388</td></tr>
<tr><td>Screen2(F)</td><td>60992</td><td>60996</td></tr>
<tr><td>Text</td><td>29100</td><td>29096</td></tr>
<tr><td>Lines</td><td>493432</td><td>493444</td></tr>
<tr><td>Lines2</td><td>30132</td><td>30132</td></tr>
<tr><td>Rectangles</td><td>39768</td><td>39768</td></tr>
<tr><td>Rectangles(F)</td><td>772476</td><td>772500</td></tr>
<tr><td>Circles(F)</td><td>905624</td><td>905576</td></tr>
<tr><td>Circles</td><td>1010340</td><td>1010236</td></tr>
<tr><td>Triangles(F)</td><td>284252</td><td>284240</td></tr>
<tr><td>Triangles</td><td>331976</td><td>331904</td></tr>
</table>

***

**Multi Instance mode - ESP8266 (NodeMCU 0.9) , ILI9163C (yellow pin), ILI9163C (black pin)**<br>
I've got also several boards NodeMCU 1.0 that uses ESP826612E, one of this board has a very weak SCLK output and not working with double display because the signal was so weak that display not working. Generally I have noticed that ESP8266 SCLK is weak, about 1.8 to 2.6V pp, much lower than MOSI and CS or GPIO.<br>

<table>
<tr><td>Display side</td><td>ESP8266(NodeMCU 0.9) pin</td></tr>
<tr><td>CS1</td><td>16</td></tr>
<tr><td>A0(1)</td><td>5</td></tr>
<tr><td>CS2</td><td>4</td></tr>
<tr><td>A0(2)</td><td>0</td></tr>
<tr><td>rst1</td><td>10K to +3v3</td></tr>
<tr><td>rst2</td><td>10K to +3v3</td></tr>
<tr><td>sck1</td><td>D5 (sclk)</td></tr>
<tr><td>sck2</td><td>D5 (sclk)</td></tr>
<tr><td>sda1</td><td>D7 (mosi)</td></tr>
<tr><td>sda2</td><td>D7 (mosi)</td></tr>
<tr><td>led (1 & 2)</td><td>100R to +5V</td></tr>
<tr><td>gnd</td><td>gnd</td></tr>
<tr><td>vcc</td><td>+5V</td></tr>
</table>

![ESP8266 front](https://github.com/sumotoy/TFT_ILI9163C/blob/Docs/images/ESP8266Double.jpg)<br>
[![nano test](http://img.youtube.com/vi/HrIUo7IxyB4/0.jpg)](http://www.youtube.com/watch?v=HrIUo7IxyB4 "ESP8266 setup")
{click over image for video}<br>
**ESP8266/multiple_bench.ino**
<table>
<tr><td colspan="3"><b>1.0p7 - Esp8266, double display</b></td></tr>
<tr><td colspan="3">Note: CPU Frequency = 160Mhz</td></tr>
<tr><td><b>Test</b></td><td>Yellow Pin (microSecs)</td><td>Black Pin (microSecs)</td></tr>
<tr><td>Screen(F)</td><td>35254</td><td>35244</td></tr>
<tr><td>Screen2(F)</td><td>35919</td><td>35881</td></tr>
<tr><td>Text</td><td>8746</td><td>8633</td></tr>
<tr><td>Lines</td><td>304034</td><td>303789</td></tr>
<tr><td>Lines2</td><td>17518</td><td>17447</td></tr>
<tr><td>Rectangles</td><td>23112</td><td>23067</td></tr>
<tr><td>Rectangles(F)</td><td>414652</td><td>414614</td></tr>
<tr><td>Circles(F)</td><td>488612</td><td>488481</td></tr>
<tr><td>Circles</td><td>542425</td><td>542192</td></tr>
<tr><td>Triangles(F)</td><td>117735</td><td>117674</td></tr>
<tr><td>Triangles</td><td>146612</td><td>146429</td></tr>
</table>
