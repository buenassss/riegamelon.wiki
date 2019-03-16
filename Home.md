Welcome to the riegamelon wiki!
This project is based on [My Sensors](https://www.mysensors.org/)
[[images/sensorlitium.jpg]]
# Humidity Sensor
First version of humiditysensor based on [Office plant monitor](https://www.mysensors.org/hardware/plant_monitor)
* Arduino nano 3V
* 1 litium battery 18650 (3.7v)
* 1 humidity Sensor connected to A0/A1 pins
* 1 RFM69HW 868Mhz
[[images/humiditysensor.jpg]]
# Raspberry gateway
According to my sensors, we need enable SPI, to connect one RFM69HW and compile mysensors for raspberry with RFM69hw & ethernet support.
To enable SPI, enter to your raspberry and run
```
sudo raspi-config, Advanced -> SPI -> yes
reboot
```
Download mysensors
```
git clone https://github.com/mysensors/MySensors.git --branch master
cd MySensors
./configure --my-transport=rfm69 --my-rfm69-frequency=868 --my-is-rfm69hw --my-gateway=ethernet --my-port=5003
make
sudo make install
sudo systemctl enable mysgw.service
```
Connect your RFM69 to raspberry 2/3
![Raspberry pi 2/3 connections](https://www.mysensors.org/uploads/57c1a876f40891c215911e40/image/RP2_Pinout-v2.png)
![RFM69HW](https://www.mysensors.org/uploads/57c1a2411730a6c715b6b1b0/image/RFM69.png)

| Raspberry | RFM69 | Arduino | Color |
| --- | --- | --- | --- |
| GND | GND | GND | Black |
| 3.3V	| VCC	| 3.3V | Red |
| 24	| NSS	| 10 | Yellow |
| 23	| SCK	| 13 | Green |
| 19	| MOSI	| 11 | Blue |
| 21	| MISO	| 12 | Violet |
| 22	| DI00	| 2 | Gray |
| | ANA	| Antenna* | Antenna* |
| | RST	| Not used ** | Not used ** |

And the final result is:
[[images/raspberry-rfm69hw.jpg]] 
# Antenna construction
According [thethingsnetwork.org](https://www.thethingsnetwork.org/forum/t/antenna-length-for-868-and-433-mhz/5378/5), 868 MHz band is thus 299.792.458 / 868.000.000 = 34,54 cm. Half of this is 17,27 cm and a quarter is 8,63 cm. You can use it a screw driver and some wire.
[[images/antenna.jpg]]

If you want to reduce power consumption, please DON'T CUT the lines to disable power led and/or power regulator. You have to unsolder it! and do the same for power led. If you cut the lines, you'll never download code to your arduino.
[Reduce power consumption](http://www.home-automation-community.com/arduino-low-power-how-to-run-atmega328p-for-a-year-on-coin-cell-battery/)

# Final result
At the end, with one litium battery and all components solded the final result is:
[[images/sensorlitium.jpg]]

# Other batteries
With CR2025 I don't have enough mah and it only works for some minuts/1 hour. But I don't want to remove the photos :P
[[images/sensor2pilas.jpg]]
[[images/sensorEnPlanta.jpg]] 

# Some recomendations
Use sockets! It's very useful if you want to change your arduino or whatever. Maybe one day you will want to use for another things ;)

# References
* [Office plant monitor](https://www.mysensors.org/hardware/plant_monitor)
* https://www.youtube.com/watch?v=tr07ZZI9iE8
* https://www.mysensors.org/hardware/rpi-gw-nrf
* [Raspberry pi as Gateway](https://www.mysensors.org/build/raspberry)
* https://github.com/home-assistant/home-assistant
* [DomoticZ](https://github.com/domoticz/domoticz)
* [Calaos](https://github.com/calaos)
* [thethingsnetwork.org](https://www.thethingsnetwork.org/forum/t/antenna-length-for-868-and-433-mhz/5378/5)
* [Reduce power consumption](https://www.iot-experiments.com/arduino-pro-mini-power-consumption/)