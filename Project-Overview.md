# Overview
## RFID Badge Based Security System

The aim of this project is to develop a mock security system based on RFID Tags. An RFID tag has a unique number (UID) associated with it. An RFID reader can scan the tag, deduce the UID, and transmit it to a controller (RPi 3B) via UART serial. The controller can compare the received UID to a list of stored UID's in a database to determine the access priviledges, if any, of the scanned tag. Custom data can also be stored with each UID in the database such as names or time of last scan. A real security system, after scanning the tag, will perform an action such as unlocking a door. My mock security system's action will be printing the result of the tag scan to a connected computer using a socket connection along with any associated data. This connected computer will also be used to command the controller in order to add, remove, or modify tags in the system.

## Goals
* Use buildroot to build and configure images for RPi 3B
* Communicate with peripherals using UART Serial
    * Receive UID strings from RFID reader
* Communicate with RPi from connected computer using sockets
    * Send commands to RPi
    * Receive tag information and command response from RPi
* Be able to add, modify, and delete tags
* Retain tag database between power cycles

## Project Motivation
* Learn how to use buildroot to build and deploy code on real hardware
* Learn how to communicate with serial peripherals on an embedded linux system

## Block Diagram
![](https://github.com/cu-ecen-aeld/final-project-zeog1488/blob/main/Block_Diagram.png)
# Target Build System
I will use Buildroot as for my target build system.

# Hardware Platform
I have loaned one Raspberry Pi 3B from the E-Store for developing this project.

# Open Source Projects Used
No open source projects are planned to be used.

# Previously Discussed Content
May use some parts of aesdsocket for RPi socket server code.

# New Content
New content to be covered:
* Socket communication with remote (Laptop client to RPi server)
* Serial communication with peripherals

# Shared Material
N/A

# Source Code Organization
Buildroot repository will be hosted at [final-project-zeog1488](https://github.com/cu-ecen-aeld/final-project-zeog1488)

RPi server and RFID reader driver code will be hosted hosted at [final-project-source-zeog1488](https://github.com/zeog1488/final-project-source-zeog1488)

# Schedule Page
The scedule page is [here](https://github.com/cu-ecen-aeld/final-project-zeog1488/wiki/Project-Schedule)