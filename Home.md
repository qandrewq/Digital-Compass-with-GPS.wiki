# Introduction

This project focuses on combining the functionality of a magnetometer and a GPS chip in order to determine a user's heading and the heading to a destination. The project fulfilled the final project of ECE 387, Embedded System Design, at Miami University.

# Purpose

The digital compass/GPS would enable hikers to find their way back to their cars or home bases with further development. Understanding the direction one is facing and the direction of a destination is the powerful knowledge that can't be obtained from a regular compass. With this device, a hiker would be able to walk aimlessly and have the ability to find their way back to their set home base.

# How it Works

Hard coded into the device is a set GPS location that will serve as the destination for the device. Turning on the device, it will automatically start the calibration process. At this time the user must rotate the device, parallel to the ground in a full circle. This will enable the magnetometer to measure the local magnetic field to determine what direction the user is facing. As long as the user is outside and there are ideal conditions for obtaining a GPS fix, the GPS chip will connect to at least two different satellites, enabling the system to know the longitude and latitude of the user. With this information, the system will be able to communicate the heading toward the destination and the heading of the user. The user will then be able to change their heading in order to compensate for the GPS information.

# Components

## Magnetometer

The MAG3110 chip on this device reads the magnitude of the magnetic fields around the sensor. The way that 