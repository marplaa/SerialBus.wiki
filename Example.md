Here is a minimal example using an arduino pro mini, arduino nano and a computer running linux:

# Breadboard setup:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/serialbus_test_promini_nano.png?raw=true)

Arduino test code for the slave:

```C++
#include "SerialBus.h"

// This devices address, 1-31
const byte myAddress = 10;

// The pin connected to DE and RE of the MAX485
int max485Pin = 2;

// Declaration before usage!
void new_message(byte msg[], int len);

SerialBus bus(&Serial, 19200, myAddress, new_message, max485Pin);

void setup() {
  Serial.begin(19200);
  //Starting the bus AFTER Serial.begin()
  bus.start();
}

void loop() {

  // Wait for data on the serial port
  if (Serial.available()) {
    bus.check();
  }

}

/**
   If a valid message is received,
   the message and length of the message are passed to this method
*/
void new_message(byte msg[], int len) {
  // just echo the message
  bus.sendData(msg, len);
}
```