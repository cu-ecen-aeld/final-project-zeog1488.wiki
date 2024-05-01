# Overview
This page provides an overview of Zehariah Oginsky's contribution to the AESD Final Project
# Outline
[Video](https://youtu.be/vTNQwaNtg78)
* Demonstrates hardware setup
* Demonstrates socket connection setup
* Demonstrates adding new tags to system
* Demonstrates scanning tag
* Demonstrates editing existing tag
* Demonstrates deleting tag
* Demonstrates socket disconnect and reconnect
## Challenges
My most difficult challenge when implementing this project were:
* Establishing reliable serial communication with the RFID reader
* Debugging 
## Lessons learned
The most important topics I learned from this project were:
* Always try to debug on the development machine whenever possible. Debugging and iterating on the RPi is much more difficult.
* Ensure that any drivers required to communicate with a given peripheral are running.
* If a serial peripheral has the option to communicate over USB prefer the latter option as the raw serial port can be less reliable.