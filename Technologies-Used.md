## Hardware
* Arduino UNO
* Arduino Nano
* DHT11 Temperature and Humidity Sensor
* Potentiometer
* 3 push buttons

In order to take in the serial data, my physical setup can be seen in the wiring diagram pictured below.

![image](https://github.com/Sbutler8/analog-to-digital-dash/blob/9e75a11006dbbc9d22f0d068deb1de353c3dc331/WD.png)

## Software
### Frontend
* React
* Redux
* HTML
* Custom SVG
* Loading-io third party software for dynamically changing SVG gauges
* WebSocket
* Johnny-Five: third party software with built in libraries to interact with serial data coming and going from Arduiino
### Backend
* Ideally Flask (but have no sample socket.io with JS WebSocket example to go off of)
* Flask SocketIO
* Flask-SQLAlchemy