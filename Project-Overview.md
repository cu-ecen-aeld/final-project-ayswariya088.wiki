# Industrial Temperature Monitoring and Control System
# Overview
The project aims to prototype a temperature monitoring and control system for industrial applications based on real-time parameters measured by a temperature sensor. In an industrial environment, it's highly critical to maintain precise temperatures especially if it has high-voltage devices like VFDs, APFCs, generators etc. The temperature is measured using TMP102 (I2C) sensor. The main processor-RaspberryPi3 is configured with a kernel image generated using build root and is interfaced with LED to indicate the load status. This proposed temperature control system provides temperature information through the console(monitor). Based on the threshold set, the load(i.e Air conditioner) can be turned off/on. 
# Block Diagram
![image](https://user-images.githubusercontent.com/112114712/230801613-453609b7-662e-4bfd-89bd-9e0b235704fb.png)
# Target Build System
I will use buildroot as the target build system.
# Hardware Platform
1. Raspberry PI 3-1
- borrowed from E store
2. TMP 102 Temperature Sensor 
- will buy myself
# Open Source Projects Used
1. [Libgiod for LED](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git)https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)
# Previously Discussed Content
# New Content
# Shared Material
# Source Code Organization
# Schedule Page