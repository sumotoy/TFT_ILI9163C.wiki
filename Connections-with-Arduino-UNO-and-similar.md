All ILI9163C at the time I'm writing this are working at 3v3 logic levels, this mean that arduino UNO and similar cannot work on out the box with this display!<br>
Despite what I've readed around, the datasheet is clear, ILI9163C will not support 5V logic levels!<br>
I maded a simple test with 2 display I have here with damaged backlight, drived at 5V logic level directly from arduino UNO and results was:<br>
Both worked for some hour but one stopped to work after a couple of hours and never get back, the other worked for 5 hours than I've seen some garbage on screen, made a power cycle and worked again<br>
Why survived? Probably because the my USB doesn't provide 5V but 4.75, plus there's a protection diode and my board is a nano clone chinese, it use cheap silicon diode (not Skottky) so there's another 0.7 v dropoff, so at the end I got 4v. This probably is not enough to fry the ILI but of course it work well over range and it can fail in any moment.<br>
In short, do not trust who say ILI is 5V compatible, it's not!
You need a logic converter like HFC4050 or similar, powered at 3v3 between Arduino (or similar) and ILI9163C!<br>

Schematics come soon...<br>
