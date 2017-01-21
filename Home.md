This arduino library provides a basic way to exchange messages between up to 31 arduinos and a computer, where the computer acts as the master, the arduinos as slaves. 

I had a project where I had three arduinos acting as sensors and a Raspberry Pi with a database and some scripts to analyse the data. Needing a reliable way to get the sensor's data to the Raspberry pi over a distance of ca. 10 meters, I found the best way was using a RS485 based bus network. I didn't want to use a wireless connection because I had to lay cables for the sensor's power supply anyway and figured a cable based communication might be more reliable and easier to implement.

So the basic way my setup works is as follows:

![arduino and raspberry pi over RS485](https://github.com/marplaa/SerialBus/blob/master/docs/images/setup01.png?raw=true)

1. a script on the Raspberry Pi (master) sends a request to a slave (arduino), e.g. get the current sensor reading
2. the slave (arduino) returns the sensor value
