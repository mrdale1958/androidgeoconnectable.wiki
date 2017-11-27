Clone our image:
Download [Sensor server SD Card Image](sensorserver.img)

Build your own image:
raspbian Stretch
set python 3 as default
pip install websockets
sudo mkdir /var/log/tilty
sudo a+w /var/log/tilty
git clone https://github.com/mrdale1958/phidgetswebsockets.git
crontab -e
i
@boot ~pi/phidgetwebsockets/sensorserver 2>1 /var/log/tilty/cronlog
ESC
:wq
