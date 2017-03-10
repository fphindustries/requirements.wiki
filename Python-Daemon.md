Running on the Raspberry Pi, a Python script that has a configurable scheduler to read data from sensors and post the data to the [App Service](web-application). This script should be set up as an autostart daemon.

The various sensors that it will be reading from will need to be read on different intervals. An ambient temperature sensor might only be read once an hour, but wind speed will probably be read every 10 seconds or so. Each sensor should have a string key (e.g. "insidetemp1" or "windspeed1") with a define polling interval. 

At another configurable interval, such as once an hour, collected sensor data will be posted to the app service for aggregation and logging.

Each sensor should also have defined thresholds to trigger an alarm state, such as if the interior temperature goes below freezing, or if a water sensor is tripped. This should result in an immediate post to the app service to notify users.