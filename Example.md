Here is a minimal example using an arduino pro mini, arduino nano and a computer running linux:

# Breadboard setup:

![](https://github.com/marplaa/SerialBus/blob/master/docs/images/serialbus_test_promini_nano.png?raw=true)
[larger version](https://github.com/marplaa/SerialBus/blob/master/docs/images/serialbus_test_promini_nano.png?raw=true)

Arduino test sketch for the slave (to be loaded onto the left Arduino, in this case an Arduino pro mini)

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

Arduino sketch for the RS485 <-> USB bridge (to be loaded onto the right Arduino, in this case the Arduino Nano):

```C++
#include <AltSoftSerial.h>

AltSoftSerial mySerial;

char serialNum[] = "ABCD\n";

void setup() {
  // Open serial communications and wait for port to open:
  Serial.begin(19200);
  pinMode(11, OUTPUT);
  digitalWrite(11, LOW);
  while (!Serial) {
    ; // wait for serial port to connect. Needed for native USB port only
  }

  // set the data rate for the SoftwareSerial port
  mySerial.begin(19200);

  boolean ready = false;
  String input_str = "";

  while (!ready) {
    input_str = Serial.readStringUntil('\n');
    if (input_str.endsWith("identify")) {
      ready = true;
    }
  }
  delay(100);

  Serial.print(serialNum);
}

void loop() { // run over and over
  if (mySerial.available()) {
    Serial.write(mySerial.read());
  }
  if (Serial.available()) {
    digitalWrite(11, HIGH);
    while (Serial.available()) {
      mySerial.write(Serial.read());
    }
    mySerial.flush();
    digitalWrite(11, LOW);
  }
}
```

Python "echo" test script:

```python
from SerialBus import SerialBus

serialbus = SerialBus(baud = 19200, serialnum="ABCD")

while True:

    cmd = input('Send: ')
    answer = serialbus.send_request_wait(10, bytes(cmd, 'UTF8'))
    answer_str = "";
    for char in answer:
        answer_str += (chr(char))
    print(answer_str)
```

## Explaination:

Python script:

```python
serialbus = SerialBus(baud = 19200, serialnum="ABCD")
```
What happens here is that the script opens all serial ports one after another, sends the line "identify" and waits a short amount of time until the line "ABCD" is returned. If it is not returned in time, or the port is in use, it moves on to the next serial port.

```python
cmd = input('Send: ')
answer = serialbus.send_request_wait(10, bytes(cmd, 'ascii'))
```
the script waits for a command line input. Then it turns the input string into a list of bytes `bytes(cmd, 'ascii')`,  and sends the reqest to the slave with address 10.

```python
answer_str = "";
for char in answer:
    answer_str += (chr(char))
    print(answer_str)
```
`answer` is the slaves answer as a list of bytes. The for-loop puts it into a string and prints it to the screen.