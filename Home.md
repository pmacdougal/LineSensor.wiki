Welcome to the LineSensor wiki!
![Line sensor boards](https://github.com/pmacdougal/LineSensor/blob/main/WIN_20240331_16_40_53_Pro.jpg)


# Theory of Operation
The line sensor board has three pins labeled S,V,G which stand for Signal, Vcc, and Ground.  You will connect these three pins to your processor.  The QRD1114 sensor on the board contains an IR LED and a phototransistor.  The LED is powered all of the time.  The phototransistor conducts based on how much reflected IR light it sees.  When no reflected light is seen, the Signal pin will be roughly Vcc volts.  When lots of reflected light is seen, the Signal pin will be roughly zero volts.  Connect the Signal pin to an analog input on your processor.  Use an analog read to monitor what voltage is present on the Signal pin.  There are several factors that determine how much light the phototransistor sees.  Obviously, the color of the surface is what we are looking for.  Different color paints reflect IR light differently.  Hopefully, white paint will reflect more light than black paint.  But, it depends on the brand and the finish (gloss vs satin).  Another factor is the distance that the light travels from the LED to the surface and back to the phototransistor.  The closer the surface, the more light is seen and the lower the voltage.  A third factor is ambient IR light.  There is a "daylight filter" on the QRD1114 sensor to try to prevent sunlight from changing the Signal value.  But, a crafty robot might shine IR LEDs to try to overpower their opponents line sensors.  In order to get good results, you will want to eliminate the factors other then surface color.  You may want to shield your sensor to avoid IR light shining in.  You should mount your line sensor in a manner that maintains a consistent distance above the surface.  3mm (1/8") is a good spacing to shoot for.  If your sensor gets lifted up (e.g. your robot tips), you will think that the surface is more "black" than it really is.  Different playing fields may have different paint or may be cleaner or dirtier than others.  Having a way to adjust the threshold that you use for deciding white/black is a good idea.


# BOM

## Circuit board

 - https://oshpark.com/shared_projects/nwTzKFE1
 - $1.85 for three boards as of 3/31/2024

## QRD1114 sensor

 - https://www.sparkfun.com/products/246
 - $1.05 for one as of 3/31/2024
 - Datasheet: https://www.sparkfun.com/datasheets/BOT/QRD1114.pdf

## 10k resistor (0805)

 - pullup for the phototransistor
 - $0.10 as of 3/31/24 https://www.digikey.com/en/products/detail/yageo/RC0805FR-0710KL/727535
  
## 330 resistor (0805) or 220 resistor (0805)

 - current limiting resistor for the LED
 - use the 330 for 5v processors and use the 220 for 3v3 processors
 - $0.10 as of 3/31/24 https://www.digikey.com/en/products/detail/yageo/RC0805FR-07220RL/727741
 - $0.10 as of 3/31/24 https://www.digikey.com/en/products/detail/yageo/RC0402FR-07100KL/726526

## 3 pin header 0.1 spacing

 - $1.75 as of 3/31/24 https://www.sparkfun.com/products/116


