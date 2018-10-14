Welcome to the riegamelon wiki!
This project is based on [My Sensors](https://www.mysensors.org/)
# Humidity Sensor
First version of humiditysensor based on [Office plant monitor](https://www.mysensors.org/hardware/plant_monitor)
* Arduino nano 5V
* 2 batteries CR2025 (3v+3v)
* 1 humidity Sensor
* 1 RFM69HW 868Mhz
[[images/humiditysensor.jpg]]
# Raspberry gateway
![Raspberry pi 2/3 connections](https://www.mysensors.org/uploads/57c1a876f40891c215911e40/image/RP2_Pinout-v2.png)
[[images/raspberry-rfm69hw.jpg]]
# Antenna construction
According [thethingsnetwork.org](https://www.thethingsnetwork.org/forum/t/antenna-length-for-868-and-433-mhz/5378/5), 868 MHz band is thus 299.792.458 / 868.000.000 = 34,54 cm. Half of this is 17,27 cm and a quarter is 8,63 cm. 
[[images/antenna.jpg]]
# References
* [Office plant monitor](https://www.mysensors.org/hardware/plant_monitor)
* https://www.youtube.com/watch?v=tr07ZZI9iE8
* https://www.mysensors.org/hardware/rpi-gw-nrf
* [Raspberry pi as Gateway](https://www.mysensors.org/build/raspberry)
* https://github.com/home-assistant/home-assistant
* [DomoticZ](https://github.com/domoticz/domoticz)
* [Calaos](https://github.com/calaos)
* [thethingsnetwork.org](https://www.thethingsnetwork.org/forum/t/antenna-length-for-868-and-433-mhz/5378/5)