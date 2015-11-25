# The Potentiometer
![potent](http://extra-parts.com/images/potentiometer_single_pin.jpg)

The Potentiometer is a component with 3 pins which features a turnable knob that controls electrical resistance, either increasing or decreasing it as it manipulated by hand. With the variable resistance we can control the voltage passing through the pot to the circuit. 

It's internal components feature a metallic 'wiper' that makes contact with the 'resistive track' which is made of a conductive material [generally carbon/graphite] that offers some resistance. This wiper acts as a path between the resistive track to the middle pin/track. As the signal traverses the track the resistance is proportional to the distance (how far across the carbon track the signal has to travel).

![tracks](http://www.engineersgarage.com/sites/default/files/imagecache/Original/wysiwyg_imageupload/4214/20_0.jpg)

Therefore the output sends a signal to the circuit based upon the level of resistance that it is set to. For example, with an Arduino, as one turns the knob the values can be anywhere between 0v on one side to 5v on the other.

This signal may be read by the Arduino board as an analog value. This analog value in turn may be used in many applications - controlling the blink rate of an LED, dimming lights, or fading audio. 

Connecting it to an Arduino board is fairly simple. The potentiometer has three pins; connect one on either end to ground, the other to 5v, and the middle pin to analog input 2. 

Example:

![ex_con](https://www.arduino.cc/en/uploads/Tutorial/potentiometer.jpg)


