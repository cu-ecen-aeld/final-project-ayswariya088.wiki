# Overview
The project aims to prototype a temperature monitoring and control system for industrial applications based on real-time data collected from the temperature sensor. In an industrial environment, especially where there are high-voltage devices like VFDs, APFCs, breakers etc maintaining room temperature is critical. <br/>

My project is based on RaspberryPi3, configured with a kernel image generated using build root. I have utilized an I2C-based temperature sensor TMP102 to collect real-time temperature data. I had to integrate this I2C-based sensor into the build root image, and for that, I have included necessary i2c handling packages and drivers. Based on the threshold temperature of 25 degrees C, I have to control the Air Conditioner to turn it on when the temperature exceeds that limit. In the project, LED is interfaced with GPIO configuration to indicate the load. All temperature data collected is stored in a local file and the same information can be displayed through the console(monitor).To make the data logging more accessible for users, I have designed an Apache based web server which can display the data logged inside the file.

# Video Outline
Click here to see the [demo video](https://drive.google.com/file/d/1M_GSOr4nBW5mQvIvHt0If_r-MBWoKdPR/view?usp=share_link)
The video demonstrates:
- Project overview
- Buildroot Setup for the RPi3
- Integration of I2C sensor and data logging
- Wifi setup for enabling ssh and for the web server
- GPIO configuration and testing using pigpio and libgpiod Library
- Integrating Apache-based web server 
- Combined Application code and functional demo
# Challenges
Various challenges and learning happened while doing the projects. Major challenges are :
- Buildroot setup: While setting up build root, I came across merge conflicts and was not able to test by running QEMU. I resolved the merge conflict that occurred with the README file and had to change the defconfig file with raspberrypi3_64_defconfig to use the QEMU.
- Data logging with a temperature sensor: I wanted to save the data collected from the temperature sensor to a local file. It was a challenge, to figure out how to integrate it with the image, finally, I figured out the issue was with the path given.
- GPIO configuration: For testing GPIO I used a sample gpiotest.sh script, it was written for bash shell, I had it modified to shell script since bash wasn't enabled in my image. 
- Apache server: I wanted to create a web server for my project so that data can be displayed. Using the NGINX server was a good option, but I wanted to do something different, so I chose the Apache web server. It was challenging to figure out how I can open my txt file through the server. I resolved it by using PHP scripting and Integrating the necessary packages. The steps taken are given [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Adding-a-web-server-to-your-Buildroot-project).

# Lessons Learned
- how to setup build root image in a hardware platform like RPi3
- how to integrate I2C-based sensors to buildroot image
- how to log data to a text file and use rootfs_overlay for adding the startup scripts
- how the application code for the temperature sensor can be included in the image using external packages
- Wi-Fi setup in the Rpi
- GPIO configuration using libgpiod library and testing them
- Building Apache web server