# Industrial Temperature Monitoring and Control System
# Overview
The project aims to prototype a temperature monitoring and control system for industrial applications based on real-time data from the temperature sensor. In an industrial environment, it's highly critical to maintain precise temperature especially if it has high-voltage devices like VFDs, APFCs, generators etc. The temperature is measured using TMP102 (I2C) sensor. The main processor-RaspberryPi3 is configured with a kernel image generated using build root and is interfaced with LED to indicate the load status. This proposed temperature control system provides temperature information through the console(monitor). Based on the threshold set, the load(i.e Air conditioner/heater) can be turned off/on. In order to view the data collected, I will be using an Apache-based web server.
## Goals
- Creating custom embedded Linux image using build root in raspberry pi-3
- Interfacing Tmp102 sensor using I2C for temperature data.
-Integrating I2C driver for the above.
- Interfacing LED with RPi-3 on buildroot using GPIO driver
- Building an Apache web server to display the data collected
## Motivation
Main motivation is to implement embedded Linux image using buildroot in the hardware RPi-3. Also, it gives the opportunity to learn about GPIO and I2C drivers. The idea behind the project was the criticality of temperature in industrial areas, especially in VFDs, where there is a chance of fire if the temperature is not monitored properly. 
# Block Diagram
![image](https://user-images.githubusercontent.com/112114712/235380880-5847917e-f166-4a86-b77d-1e3a57d3dcf5.png)
# Target Build System
I will use buildroot as the target build system.
# Hardware Platform
1. Raspberry PI 3-1
- borrowed from E store
2. TMP 102 Temperature Sensor 
- will buy myself
# Open Source Projects Used
1. [Libgiod for LED](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)
2. [I2C Example](https://github.com/shenki/linux-i2c-example/blob/master/i2c_example.c)
3. [I2C for RPi](https://elixir.bootlin.com/linux/latest/source/include/linux/i2c.h)
# Previously Discussed Content
- Buildroot implementation to build custom Linux image (Assignments - 4, 5, 7, 8 and 9)
- Linux Device Drivers (Assignments- 7, 8 and 9)
# New Content
1. Buildroot configuration on Raspberry Pi 3
2. I2C- implementing serial communication protocol on buildroot.
3. GPIO configuration on buildroot.
3. Building a Apache webserver
# Shared Material
- [RPi hardware support](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support) 
- [RPi hardware hints](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints)
- [WIFI setup](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Wifi-Configuration)
- [GPIO test using pigpio library](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/pigpio-library-and-GPIO-Fault-detection)
- [using Libgpiod](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Libgpiod-as-a-replacement-of-WiringPi)
# Source Code Organization
- Buildroot Repository will be hosted at [Buildroot code](https://github.com/cu-ecen-aeld/final-project-ayswariya088)
- Application code will be hosted at [Application code](https://github.com/ayswariya088/final-project-assignment-ayswariyakannan)
# Schedule Page
Click here for [Schedule](https://github.com/users/ayswariya088/projects/2/views/1?groupedBy%5BcolumnId%5D=39090256)
# Student Video Demos
Click here for [Final Project Video wiki page](https://github.com/cu-ecen-aeld/final-project-ayswariya088/wiki/Ayswariya's-Final-Project-Video) 
