---
title: Hardware V2.0
---

## Overview

Due to time and budget constraints, only one iteration of the PCB was ordered and tested. However, 
the final project had some issues that had to be addressed in order to get it functioning. 

First, there was the issue of the PIC18F57Q43 Curiosity Nano's onboard voltage regulator. In my initial design, I had the 
Curiosity Nano powered through the VBUS pin, which is the same way it receives power when connected via USB. 
The Curiosity Nano's programmer has an onboard voltage regulator that can step down the voltage to 3.3V for
the microcontroller itself (or in my case, leave the voltage at 5V). My hope was to avoid any issues with my
external 5V regulator not providing the correct voltage/current to the microcontroller by doing this. Initially,
powering the Curiosity Nano via VBUS worked fine, but when I introduced the LCD, there were issues. Somehow,
voltage was leaking from the LCD through the digital pins it was connected to to the microcontroller. This voltage
was small, only about 2V, but when the entire PCB was powered, the Curiosity Nano's programmer would see that the
microcontroller's voltage was not zero and too low, and then it would refuse to boot. Removing the LCD and then replacing
it once the microcontroller booted up fixed this issue, but it wasn't ideal. The solution was to not use VBUS at all, and instead 
to tie VOFF to ground and power the microcontroller through VTG directly. I was able to modify the PCB to accomodate this change,
but a future revision would include this.

Second, there was the issue of the pressure sensor I selected. The sensor itself worked as I anticipated, but the package 
was the problem. All the sensors I found were similarly sized, but this one had surface mount pads underneath the sensor, 
making soldering it extremely difficult. I accidentally removed the pads off one of my sensors, forcing me to use my backup sensor. 
Additionally, the pressure port was very small and short, making any kind of secure pneumatic connection incredibly difficult. This 
ended up being the source of an air leak in my pneumatic system, preventing the blood pressure cuff from retaining pressure long enough 
to get a good reading. I wasn't able to fix this air leak in time for the class demonstration. I initially selected this sensor because of its superior overpressure protection and because it was specifically designed for this purpose. However, in a second revision of this project I would likely select the Aratas (Omron) 2SMPP-03, which was another option that I considered. It was similarly priced, but its surface mount pads were on the outside of the sensor, and the pressure port was longer and barbed, which would have made the whole assembly process much easier. The only downside is it would require another 
op amp to generate a constant current source.

Lastly, although this wasn't technically an issue, the pump and valve were rated around 5V, but I powered them using an H-Bridge connected 
to 9V. Because of the ~1.2V drop from the H-Bridge, it was closer to 8V, and I used a high frequency PWM (1kHz) to lower the average voltage 
sent to the actuators. This did work, but it likely reduced the power of both components while increasing operating noise. I chose not to use 
my linear voltage regulator for the supply because it likely would have gotten too hot under the ~1A max current draw from the actuators. In a second hardware 
revision I would likely switch my regulator to something like a buck converter to provide sufficient amperage for the actuators at the correct voltage 
without overheating.

All other aspects of the board functioned as intended, and I wouldn't change them in a future revision.