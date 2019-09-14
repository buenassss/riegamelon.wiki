# Depth sensor to control how many water there are in the tank

The level of the water in the tank is another variable that you need to know to avoid that your pumps will damage.

The easy way to know it is using an ultrasound sensor like HC-SR04.

[[images/hc-SR04.jpg]]

To read the value of that sensor you need to connect to two analog pins of the arduino:

| Sensor | Arduino |
| ------ | ------- |
| VCC | VCC |
| TRIG | Digital pin 9 |
| ECHO | Digital pin 8 |
| GND | GND |

I'll fix the sensor to the box cover to prevent it from getting wet.
[[images/distance-sensor.jpg]]
