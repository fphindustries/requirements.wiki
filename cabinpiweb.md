An Asp.NET Core web application implementing MVC and Web API, this app's mission is to collect data from the cabin and provide a user interface for viewing collected data.

## WebAPI
The app needs to provide a method for the pi to post a batch of sensor data. This data will contain an array of Time, Sensor, Value data. On receiving the data, the method should aggregate the collected data, storing Average, Min, and Max per hour.