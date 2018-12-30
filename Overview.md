The Airwire system, manufactured by CVP Products, is a popular wireless throttle for Large Scale Model Trains. The AirMini works with this system to decode the over-the-air signal and turn it into DCC data.

It does this with two parts, the receiver and the DCC amplifier. The receiver intercepts the over-the-air radio signal and translates that into a logic level DCC stream. That is fed into the DCC amplifier which uses battery power to boost the logic stream into a full power DCC signal that can directly power a standard DCC decoder.

The unique thing about the AirMini is that it gives you access to the DCC signal in the Arduino code. The ProMini monitors the DCC stream from the Airwire Radio Modem and decodes it into NRMA byte messages. 

You can then inspect and manipulate that data to drive any of the six programmable outputs on the AirMini if you wish.  A servo driver for up to three servos is included in the library.


