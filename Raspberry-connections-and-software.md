# Install raspberry
Download [raspbian](https://www.raspberrypi.org/downloads/raspbian/) from https://www.raspberrypi.org.
I'll choose Minimal image based on Debian.

If you are in Linux/Mac, use dd to copy img file into SD card. Remember umount your SD before execute dd command.

```sudo dd bs=1m if=~/Downloads/<date>-raspbian-<version>.img of=/dev/rdisk[n]```
 
One dd is finished, insert the SD card into raspberry and power on!
Configure your lan and access to you raspberry through ssh.

# Raspberry gateway
According to my sensors, we need enable SPI, to connect one RFM69HW and compile mysensors for raspberry with RFM69hw & ethernet support.
To enable SPI, enter to your raspberry and run
```
sudo raspi-config
Interfacing Options
SPI -> yes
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
sudo systemctl start mysgw.service
```

If you need some logs in your system, you can set in
```
sudo nano /etc/mysensors.conf
```
# Connect your RFM69 to raspberry 2/3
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

# Install DomoticZ

Install DomoticZ from [here](https://www.domoticz.com/wiki/Raspberry_Pi)
Once your DomoticZ is installed, you have to configure your system.
[Howto configure DomoticZ with mysensors](https://www.domoticz.com/wiki/MySensors)
