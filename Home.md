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
[larger version](https://github.com/marplaa/SerialBus/blob/master/docs/images/serialbus_packet.PNG?raw=true)

## Packet header

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/serialbus_header.PNG?raw=true)

Each packet starts with a 4 byte long header.

* The first byte is 255 (0b11111111) and signalizes the packet start.
* The second byte is split into 3 flag bits and 5 address bits.
    * The first bit signalises whether the packet comes from the master, i.e. every slave could be the recipent. If the bit is 0, no slave needs to listen, because the packet comes from another slave and is directed to the master.
    * The second bit signalises that the packet is an acknowledgement when coming from the master, or, if coming from a slave, a request for the master to acknowledge this packet.
    * The third bit, if coming from the master, gives the slave the permission for one packet to send. If the packet is coming from a slave, it signals that the message is longer than 55 bytes and one or more packets need to be sent after that.
    * The last 5 bits of the second header byte is the slave address, ranging from 1 to 31. The address 0 is reserved for a (not yet implemented) broadcast, for example to submit a current timestamp to all slaves at once.
* The third header byte is for now also 255 (0b11111111). Later it should be used to numerate the messages and tell into how many packets a message is split.
* The fourth header byte is the message length in this packet. Since the max packet size is 60 bytes, we need 6 bits (2^6 = 64) for the length. The first and last bit of the byte are always "1", so that the actual length is `(that_byte & 01111110) >> 1`. The message size includes the one byte XOR checksum, but not the 4 header bytes. So possible values are 1 (the checksum) for an acknoledgement or permission_to_send, to up to 56 for 55 bytes of actual message and the 1 byte checksum. 

So all in all there is an overhead of 5 bytes for each packet.

## Example packets

A packet from the master to a slave with address 7 and the message "A":

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_master_packet_01.png?raw=true)

The slave has no permission to send, so that's it.

A packet from the master to a slave with address 7 and the message "A" AND permission to send:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_master_packet_02.png?raw=true)

The slave has the permission to send one packet:
The slave with address 7 sends "B" to the master without an acknowledgement request:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_slave_packet_03.png?raw=true)

If you need to know if the master got the data, for instance if you want to reset a certain value if it was transmitted (e.g. a counter) the second bit of the second header byte is set to "1" in the message to the master.

Example:

The master requests a certain value of which the slave wants to be shure that the master received it. The slave returns that value when recieving an "A". Heres the master's request for that value:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_master_packet_03.png?raw=true)

The slave receives this, has the permission to send and requests an ACK by setting the second bit of the second header byte to 1:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_slave_packet_04.png?raw=true)

The master acknowledges the last packet:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_master_packet_05.png?raw=true)


