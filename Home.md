## Project Description

I have had a goal of converting my old 1988 Mazda's analog dashboard into a digital touch screen. In order to do so realistically I will be connecting my raspberryPi and Arduino to the On Board Diagnostics (OBD) Port in my car via serial cable. Every car's OBD port sends serial data of nearly every signal being relayed to your CAN bus. Ideally I will build a custom app robust enough to take in my cars serial data and parse it into meaningful signals and data displayed on a new digital touch screen. 

With that being said, due to the time limitation and to narrow down on complexity. I would love to "mimic" some of those signals that a real car might emit. I plan to mimic the following information and display those readings in real time:

* Speedometer: Using a potentiometer
* Temperature and humidity: Using a DH11-sensor
* Lights on/off: using a push button
* Maps component: Using Google Maps API
* Pull error codes for different year make and models of cars from db and what they mean


## MVPs
* Obtain serial data in live time and display in React components
* Alter custom SVG components to mimic a real life speedometer and gauges getting the SVGs to dynamically change as serial data comes in
* Google maps implementation
* OBD car code look up based on VIN/Year Make Model that displays information about what that error is telling you
  * Using https://api.carmd.com/member/docs API

## Bonus Features/Stretch Goals
* Google Maps to navigate you in real time with picture of car on the road
* EXTRA EXTRA bonus --> facial recognition login using Python HAAR Cascade AI Algorithm 

#### [Technologies Used](https://github.com/Sbutler8/analog-to-digital-dash/wiki/Technologies-Used)
#### [Database Schema](https://github.com/Sbutler8/analog-to-digital-dash/wiki/Database-Schema)
#### [Wire Frames](https://github.com/Sbutler8/analog-to-digital-dash/wiki/Wire-Frames)
#### [Routes](https://github.com/Sbutler8/analog-to-digital-dash/wiki/Routes)
#### [React Component List](https://github.com/Sbutler8/analog-to-digital-dash/wiki/React-Components) 