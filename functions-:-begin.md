
***
<code>begin([optional]);//initialize library</code> 

***

**optional parameters:**<br>
begin(); doesn't need any parameters, however it has an optional parameter that should be used only when library initialization occour after another library that already initialized SPI. begin(true); initialize library without perform SPI.init<br>
The complete begin function is:
**begin(**[false,true]**);**<br>
where:<br>
**optional**: **false **(init SPI and library), **true **(avoid SPI initialization but init library)



