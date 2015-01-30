# Examples

These examples assume we have a panStamp network connected established and a panStamp running the 'modem' sketch connected to a computer using a panStick USB dongle. 
 
## Connecting to a panStamp network

We need to open the serial port and talk to the modem sketch running on the locally connected panStamp.

```java
        gw = Factory.createSerial(PORT, BAUD);
        gw.open();