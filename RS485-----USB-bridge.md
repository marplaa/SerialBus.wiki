The RS485 <-> USB bridge basically forwards data comming from the USB port to a software serial port (implemented by AltSoftSerial) to a MAX485, as well as data from the MAX485 to the USB port.

To identify the bridge, after it powers up, it waits for a special message over the hardware serial port (USB port on most arduinos), returns its serial number back to the pc and then enters a loop where it forwards messages in both directions, and toggling the "send enable" ports on the MAX485.

> **NOTE:** The RS485 <-> USB sketch in the examples folder uses the AltSoftSerial Library, which will only works when RX and TX are connected to special pins on the arduino (see documentation of AltSoftSerial here)