# The Potentiometer
![potent](http://extra-parts.com/images/potentiometer_single_pin.jpg)

The Potentiometer is a component which features a turnable knob that controls electrical resistance, either increasing or decreasing it as it manipulated by hand. By doing so we can control the voltage passing through the pot to the circuit. 

It's internal components feature a 'wiper' that makes contact with the 'resistive track' which is made of a conductive material. 

Its output sends a signal to the circuit based upon the level of resistance that it is set to. For example, with an Arduino, as one turns the knob the values can be anywhere between 0v on one side to 5v on the other.

This signal may be read by the Arduino board as an analog value. This analog value in turn may be used in many applications - controlling the blink rate of an LED, dimming lights, or fading audio. 

Connecting it to an Arduino board is fairly simple. The potentiometer has three pins; connect one on either end to ground, the other to 5v, and the middle pin to analog input 2. 

Example:

![ex_con](https://www.arduino.cc/en/uploads/Tutorial/potentiometer.jpg)


