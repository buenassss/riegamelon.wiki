# Monitor humidity sensor battery

After some days controlling my humidity sensors, my mind does not understand why my batteries are not correctly managed. When I read the VCC that of my arduino, I always read 3.3v but my polimeter says that it was about 4.1v. What was happened? 

The problem was that the regulator of the arduino avoid me to read the real voltage. I was surfing by the net and I could see that if I want to read the voltage I need to connect my battery to an analog pin. But I cannot connect directly because the voltage of the battery was higher than the voltage of the arduino, the most of the time.

The way to reduce this voltage is using a voltage divider.

[[images/voldiv.png]]

In my case, I use two resistors with the same capacity because by power supply was 3.7 litium battery and the maximum voltage was 4.2V (R1 == R2 == 10k ohm)

[[images/tension-divider.jpg]]

After you read the value in the arduino, you only need to undo the tension divider mathematically in your source code and you will have the real level of your battery