The Raspberry Pi is a great device to have small local server. Are you interessted in to store your photos on a local network server. With a raspberry pi and phobox you get a cheap and easy solution. 

# The possible setup

The following diagram shows the simplified setup for phobox and a raspberry pi. All devices are in the same wifi and get access of the phobox by calling the ip address of the RPi and port 8080.

![raspberry pi setup](https://github.com/phoboxhq/phobox/raw/master/screenshots/RPi-setting.png)

# Installation

1. Get a RPi and install the latest rasbian
2. Get the phobox installation script in the raspberry pi: 
  * execute on the raspberry`wget https://github.com/phoboxhq/phobox-packaging/raw/master/phobox-on-raspberry-pi.sh`
3. Run the script `bash phobox-on-raspberry-pi.sh`

The startup on a RPi takes a while, please be patient. After that phobox runs smooth.

* Startup on Raspberry Pi 2 ~3-4 minutes
* Startup on Raspberry Pi 3 ~2 minutes
* Startup on Raspberry P 4 -> I don't have this device 😥
