** Hardware setup:
Connect Phidget accelerometer and Encoder boards to USB hub
1. Connect power to USB hub
1. Connect USB hub to Raspberry Pi
1. Connect temporary keyboard, mouse and display to Raspberry Pi
1. Set up Pi as below and insert Micro SD card in pi
1. Connect power to Raspberry Pi
1. remove keyboard, mouse and display
1. Secure under table.

** Clone our image:
1. Download [Sensor server SD Card Image](sensorserver.img)
1. Install image on Micro SD card.
1. Install micro SD card in Pi

** Build your own image:

Get a raspbian Stretch image

Install it on a microSD card

Boot the Raspberry Pi 3 with the new sd card

Connect to a wireless network (2.4 GHz with internal RasPi WiFi [if you must use 5GHz](adding-a-USB-WiFi-dongle)
`ifconfig` - note the IP address for the plan device you are using

set python 3 as default
`update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1`
`update-alternatives --install /usr/bin/python python /usr/bin/python3.5 2`
`update-alternatives --config  python` - choose python 3.5

Install Phidget libraries
`sudo su`
`apt-get install libusb-1.0-0-dev`
`wget -qO- http://www.phidgets.com/gpgkey/pubring.gpg | apt-key add -`
`echo 'deb http://www.phidgets.com/debian stretch main' > /etc/apt/sources.list.d/phidgets.list`
`apt-get update`
`apt-get install libphidget22`
Download [Phidgets Python](https://www.phidgets.com/downloads/phidget22/libraries/any/Phidget22Python.zip) 
`cd ~pi/Downloads/Phidget22Python`
`python setup.py install`


`pip install websockets` - installs package we use for inter machine communications

`sudo mkdir /var/log/tilty` - set up a space for log files, NB in egregious cases it is possible 

`sudo a+w /var/log/tilty` - needs to be writable by pi and root

`git clone https://github.com/mrdale1958/phidgetswebsockets.git` - installs the server

`crontab -e` - make the server start automatically at boot time. Choose option 3 for vim.tiny editor

`i` - enter input mode in the editor

`@reboot ~pi/phidgetwebsockets/sensorserver 2>1 /var/log/tilty/cronlog` - type in the required command

`ESC` - hit the escape key (ESC) to get out of input mode

`:wq` - write the file and exit the editor

`sudo reboot` - restart the Pi, it should be serving 