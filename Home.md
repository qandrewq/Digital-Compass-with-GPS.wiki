# Introduction

This project focuses on combining the functionality of a magnetometer and a GPS chip in order to determine a user's heading and the heading to a destination. The project fulfilled the final project of ECE 387, Embedded System Design, at Miami University.

# Purpose

The digital compass/GPS would enable hikers to find their way back to their cars or home bases with further development. Understanding the direction one is facing and the direction of a destination is the powerful knowledge that can't be obtained from a regular compass. With this device, a hiker would be able to walk aimlessly and have the ability to find their way back to their set home base.

# How it Works

Hard coded into the device is a set GPS location that will serve as the destination for the device. Turning on the device, it will automatically start the calibration process. At this time the user must rotate the device, parallel to the ground in a full circle. This will enable the magnetometer to measure the local magnetic field to determine what direction the user is facing. As long as the user is outside and there are ideal conditions for obtaining a GPS fix, the GPS chip will connect to at least two different satellites, enabling the system to know the longitude and latitude of the user. With this information, the system will be able to communicate the heading toward the destination and the heading of the user. The user will then be able to change their heading in order to compensate for the GPS information.

# Components

## Magnetometer

The MAG3110 chip on this device reads the magnitude of the magnetic fields around the sensor. The way that the magnetometer works as a compass is the 3-axis sensing ability. This ability allows the magnetometer to sense the changes in direction of the magnetic field. This enabled the ability to detect the heading of the user.

### Logic-Level Converter

The Sparkfun MAG3110 magnetometer only takes 1.95V to 3.6V signals, while the Arduino sends 5V signals. The Arduino can power a 3.3V device, however, it would need a resistor or another means to convert the signals so the magnetometer should be connected directly to the 3.3V from the Arduino and the GND should be connected to the common GND. The Adafruit BSS138 logic level converter is used to quickly and smoothly converts signals to protect the sensor. The SCL (Serial Clock) and SDL (Serial Data) pins will have their signals converted from 3.3V to 5V and vice versa using the logic level converter. The SCL and SDA pins enable the magnetometer to communicate with the Arduino via I¬2C communication. These should be connected to the corresponding pins on the Arduino, SDA to A4 (A1 to B1) and SCL to A5 (A2 to B2). The 5V should connect to the HV (High Voltage) pin while the 3.3V should be connected to the LV (Low Voltage) pin. This will enable the logic level converter to transfer signals between these two voltage levels.

##  GPS

The GPS shield interfaced with the Arduino to connect to satellites. With at least two satellite connections, it continuously collects information about the location of the device. Using the location of the user, the GPS determines the heading toward the location of the destination.

# Assembly

The assembly of this device is fairly simple because most of the wiring is taken care of by the shield. The only wiring that is necessary are the connections between the SCL and SDA pins to the logic level converter and pins providing power and to ground the line.

![](http://i.imgur.com/y1fuwMu.jpg)

# Demonstration

The video below shows the setup of the device.

https://www.youtube.com/watch?v=SYdonZsZND8

The video below shows the use of the device.

https://www.youtube.com/watch?v=NCE1dk7qpTs