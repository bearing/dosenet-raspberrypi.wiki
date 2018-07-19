# Download/Install Raspian

* There are several options for the operating system for a Raspberry Pi in general, but all of our development and testing has been done using Raspian, the officially supported OS for Raspberry Pis, which you can find [here](https://www.raspberrypi.org/downloads/raspbian/)
* There is also helpful [documentation](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) on how to copy the OS image to the SD card for your Raspberry Pi

# Setting up some basics
  * `sudo apt-get update`
  * `sudo apt-get upgrade`
  * `sudo apt-get install -y screen isc-dhcp-server lighttpd`

# Basic Python packages needed
  * `sudo apt-get install -y python python-dev python-pip`
  * `sudo pip install ipython`
  * `sudo pip install RPIO`
  * `sudo apt-get install python-rpi.gpio`
  * `sudo pip install datetime pycrypto jupyter`
  * `sudo pip install --upgrade numpy`
  * `sudo pip install matplotlib`

# DoseNet code
  * `cd ~; git clone https://github.com/bearing/dosenet-raspberrypi.git`
     * This will be enough to run all of our data acquisition for our sensors
  * `cd ~; git clone https://github.com/bearing/dosenet-web.git`
  * `cd ~; git clone https://github.com/bearing/dosenet-analysis.git`
     * These repos provide tools for hosting a jupyter notebook on the RPi that can be viewed when connected to the RPi over the AdHoc network and analyzing data

