# how to connect relay to arduino
I have an 8 relay module to manage up to 8 pumps.
The first step is understand how to connect one of this relays to the arduino and how it works.

I start connecting the central pins of the relay module to the arduino.
Connect the GND to the arduino GND pin and then the VCC to the 5V arduino pin and remember to connect your arduino uno to the USB.

Once your arduino and your relay module is connected, plug your IN1 pin of your relay to the GND and automatically your led relay switch on and you can hear a "click" and that means that your relay is activated. If you unplug, your relay switch off.

The connections are:
· GND arduino to GND relay
· 5V arduino to VCC relay
· IN 1 relay to a push button (physic) and to GND (this connection will be replaced by one of digital pins of the arduino.

# How to connect pump to relay
The relay has to act as a switch. For this reason you have to connect relay as a switch in the middle of the power supply and the pump and use an external power supply to manage my pumps.

[[images/modulo4relesarduino.png]]

The connections are: 
* GND of my power supply to GND pump (black cable cable)
* VCC of my power supply to COM relay (red cable)
* NC relay to pump (red cable)

Note: If you use the arduino as a supply but is not recommended.

To manage every single relay, you need to use one digital port of the arduino for every relay. In my case, I use only 5 relays because my arduino needs two digital pins to read the ultrasound sensor to manage how many water there are in my tank, and I don't have 5 pumps by the moment ;)


