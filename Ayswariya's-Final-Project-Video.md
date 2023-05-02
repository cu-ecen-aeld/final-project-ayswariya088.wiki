# Overview
The project aims to prototype a temperature monitoring and control system for industrial applications based on real-time data collected from the temperature sensor. In an industrial environment, especially where there are high-voltage devices like VFDs, APFCs, breakers etc maintaining room temperature is critical. <br/>

My project is based on RaspberryPi3, configured with a kernel image generated using build root. I have utilized an I2C-based temperature sensor TMP102 to collect real-time temperature data. I had to integrate this I2C-based sensor into the build root image, and for that, I have included necessary i2c handling packages and drivers. Based on the threshold temperature of 25 degrees C, I have to control the Air Conditioner to turn it on when the temperature exceeds that limit. In the project, LED is interfaced with GPIO configuration to indicate the load. All temperature data collected is stored in a local file and the same information can be displayed through the console(monitor).To make the data logging more accessible for users, I have designed an Apache based web server which can display the data logged inside the file.

# Video Outline
Click here to see the demo video
The video demonstrates:
- Project overview
- Buildroot Setup for the RPi3
- Integration of I2C sensor and data logging
- Wifi setup for enabling ssh and for the web server
- GPIO configuration and testing using pigpio and libgpiod Library
- Integrating Apache-based web server 
- Combined Application code and functional demo
# Challenges
# Lessons Learned