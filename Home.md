Welcome to the requirements wiki!

# Elevator Pitch
The overall goal of this project is to integrate software and hardware to allow a Raspberry Pi to perform caretaker functions at a remote cabin. The functions include monitoring weather, cameras, and cabin systems. When something interesting happens the owner should be notified, utilizing a cellular modem.

# Constraints
* Runs on a [Raspberry Pi 3](raspberry_pi).
* Runs on an appropriate [embedded operating system](Operating-System).
* Powered by 12 volt DC, supplied by the house batteries.
* Low power draw.
* Interfaces with a cellular data connection.
* Minimizes data sent by taking data from event sources and sending to an external site (or the cloud) that will be used to provide information to consumers.

# Features
* Monitors the [weather](weather) outside the cabin.
* Monitors the temperature/humidity inside the cabin.
* Provides snapshots of movement logged by [webcams](webcam), plus occasional pictures on a timer.
* Monitors the [voltage](power) of the house batteries.
* Monitors the input of the solar cells.
* Has a leak detector for water.
* Hooked up to a smoke detector.

# Architecture Design Decisions
* Configure PI with sensor polling interval and cell use interval
* Initially, From PI - Poll sensors for data once per hour.
* Initially, Once data polled by PI, upload to website.

# Software Components
* [Raspberry Pi Daemon](python-daemon)
* [Azure App Service](web-application)

# Reference Design
[List](reference_design) of hardware and software for reference build.

# Research
## Equipment
*  Davis Instruments (weather station equipment, etc) - www.davis.com
* ZWave - Leviton Vizia RF+
* ZWave - Cooper Aspire RF
* Elk M1G - security/automation panel
* Tibbo - microcontroller

##Systems/Software
*  WOSPi - Weather Observation System for Rasberry Pi - www.annoyingdesigns.com/wospi
*  WeeWX - Weather Station software - www.weewx.com

##Web references of similar attempts/projects
* WXForum with Ras-Pi weather station -  http://www.wxforum.net/index.php?topic=22428.0
* Weather station project - http://rpiexperimenter.blogspot.com/2014/07/weather-station-coming.html
* WXForum discussion about system options - http://www.wxforum.net/index.php?topic=27759.0
* Davis Vantage Pro 2 on Linux - http://www.joejaworski.com/weather/
* WXForum with Ras-Pi to Davis - http://www.wxforum.net/index.php?topic=30441.0
* PrivateEyePi (home security/automation systems website) - https://sites.google.com/site/gadjetnut/home
* Security System with Motion Detection / Camera - https://www.hackster.io/FutureSharks/raspberry-pi-security-system-with-motion-detection-camera-bed172
