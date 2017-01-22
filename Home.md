This arduino library provides a basic way to exchange messages between up to 31 arduinos and a computer, where the computer acts as the master, the arduinos as slaves. 

I had a project where I had three arduinos acting as sensors and a Raspberry Pi with a database and some scripts to analyse the data. Needing a reliable way to get the sensor's data to the Raspberry pi over a distance of ca. 10 meters, I found the best way was using a RS485 based bus network. I didn't want to use a wireless connection because I had to lay cables for the sensor's power supply anyway and figured a cable based communication might be more reliable and easier to implement.

# Basic features and future plans:
## implemented:
* one master - up to 31 slaves
* error detection with XOR checksum
* packet orianted communication
* max packet size is 60 byte (arduino serial buffer is 64 byte standard)

## not implemented yet:
* until now, nothing happens if a transmission error is detected other than that the message is discarded. The master script must handle that situation by setting a timeout and repeat the request. 

# Basic functionality:
So the basic way my setup works is as follows:

![arduino and raspberry pi over RS485](https://github.com/marplaa/SerialBus/blob/master/docs/images/setup01.png?raw=true)

* the **RS485 <-> USB bridge**, which is essentially an arduino that forwards data from the USB-Uart to a software serial port and vice versa and handles the "send enable" pin(s) of the MAX485.
* the three arduino pro minis in the example above are the slaves, which use the SerialBus Arduino library.
* for the wiring between the four MAX485 I used a standard CAT5 network cable, of which I used two cable wires for the power supply and two for the MAX485 pins A and B. 

The communication between the Raspberry Pi and the three arduinos works like this:

1. a script on the Raspberry Pi (master) sends a request with the corresponding slave address to the RS485 <-> USB bridge, which forwards the data 1:1 to the bus. The request includes the permission for the slave to respond.
2. all three arduinos receive the request, but only the slave with the matching address reacts. The arduino interprets the request and sends the answer over the bus to the RS485 bridge, which forwards it to the script on the Pi.

# SerialBus packet structure:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/serialbus_packet.PNG?raw=true)

## Packet header

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/serialbus_header.PNG?raw=true)
