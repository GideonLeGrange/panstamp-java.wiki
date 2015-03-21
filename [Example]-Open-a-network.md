We need to open the serial port and talk to the modem sketch running on the locally connected panStamp (usually a panStick USB device with a panStamp plugged in). Here we open the panStick connected to the serial port with a speed of 38400 bps:

```java
Network nw = Network.createSerial("/dev/ttyUSB0", 38400);
// Do things with the network 
// close when done 
nw.close();
```

In the above example the serial port used is ```/dev/ttyUSB0``` but on Windows it will be something like ```COM3```. 

# What's next
* [Receive network events]([Example] Receive network events)
* [Work with devices on the network]([Example] Work with devices on the network)