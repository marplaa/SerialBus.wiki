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

A **message**: A packet from the master to a slave with address 7 and the message "A":

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_master_packet_01.png?raw=true)

The slave has no permission to send, so that's it.

A **request**: A packet from the master to a slave with address 7 and the message "A" AND permission to send:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_master_packet_02.png?raw=true)

The slave has the permission to send one packet:
The slave with address 7 sends "B" to the master without an acknowledgement request:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_slave_packet_03.png?raw=true)

If you need to know if the master got the data, for instance if you want to reset a certain value if it was transmitted (e.g. a counter) the second bit of the second header byte is set to "1" in the message to the master.

Example:

The master requests a certain value of which the slave wants to be shure that the master received it. The slave returns that value when receiving an "A". Heres the master's request for that value:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_master_packet_03.png?raw=true)

The slave receives this, has the permission to send and requests an ACK by setting the second bit of the second header byte to 1:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_slave_packet_04.png?raw=true)

The master acknowledges the last packet:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/example_master_packet_05.png?raw=true)

A possible implementation for this could be:

```c++
/**
   If a valid message is received,
   the message and length of the message are passed to this method
*/
void new_message(byte msg[], int len) {
  if (msg[0] == 'A') {
    byte msg_out[] = "B";
    if (bus.sendDataAckWait(msg_out, 1, 1000) > 0) {
      // packet was acked by master
      digitalWrite(13, HIGH);
    } else {
      // packet was not acked in time
    }
  }
}
```

