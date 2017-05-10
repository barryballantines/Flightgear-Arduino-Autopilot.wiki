# 2017-05-09 - the AutoPilot library

Today I implemented a first draft version of the AutoPilot library and a small sketch for testing it.

The idea of the library is to wrap all I/O related code in an object oriented way, so that the sketch file keeps small and easy to read.

## Using the library

The API of the A/P library should finally work based on the following guidelines:

Use the following methods from the setup() function of the Arduino sketch to setup the pin configuration of the A/P

 - setupHeading(...)
 - setupSpeed(...)
 - setupAltitude(...)

Use the following methods to set or get values either from the setup() or from the loop() functions of the Arduino sketch:

 - setHeading()
 - getHeading()

Use the following method from the loop() function of the Arduino sketch in order to update the display of the A/P hardware

 - updateDisplay()

The AutoPilot class will also contain methods which are designed to be called on interrupts. These methods will have names like 

 - onHeadingInterrupt()
 - onAltitudeInterrupt()

These methods will not be registered to interrupt pins by the AutoPilot class itself (at least in the first versions) - interrupts must be static functions, not instance methods. So it is required to have some functions in the sketch that are delegating to the onXxxxInterrupt() methods.

## Next things to do...

I am still waiting for some hardware components, then I will start implementing and building the heading part of AutoPilot. 