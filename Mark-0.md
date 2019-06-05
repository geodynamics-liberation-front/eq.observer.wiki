# Mark 0
The Mark 0 is the prototype network seismometer.  

## Functional Design
The basic functionality of the Mark 0 is intended to be a simple seismometer with the expected characteristics of an Internet of Things (IoT) device:
* Record ground acceleration
* Make acceleration data available (for display or analysis)
* Connect to the Internet (for updates and data publishing)
* Be configurable from a phone over Bluetooth

## Bill of Materials
In thinking about what a seismometer should do, i.e. measure movement of the ground, it is important couple the accelerometer to the ground as strongly as possible. The Mark 0 is constructed with easy of building prioritized over ground coupling.  This, hopefully, makes for a good project but perhaps not so much a good seismometer.  We will address this later in the Mark 0+ version.  This bill of materials reflects certain decisions that are biased by the future direction we hope the project will go.  That said there are other choices that one can reasonably make regarding particular items which might work better for you.  For example maybe you don't want to solder, you could get components that already have pins soldered on.  

* [Raspberry Pi Zero W](https://www.adafruit.com/product/3400) - $10
* [Break-away 0.1" 2x20-pin Strip Dual Male Header](https://www.adafruit.com/product/2822) - $1
* [T-Cobbler Plus - GPIO Breakout](https://www.adafruit.com/product/2028)
* [MPU-9255](https://amzn.to/2wBQjPb) - $10
* [Breadboard &amp; Jumper Wire](https://www.adafruit.com/product/3314) $10