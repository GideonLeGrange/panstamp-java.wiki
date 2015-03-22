The ```Network``` object represents a panStamp wireless network. To obtain the ```Network``` representation for a network, we need to open the serial port and talk to the modem sketch running on the locally connected panStamp. This is usually a panStick USB device with a panStamp plugged in. 

Here we open the panStick connected to the serial port with a speed of 38400 bps:

```java
Network nw = Network.createSerial("/dev/ttyUSB0", 38400);
// Do things with the network 
// close when done 
nw.close();
```

In the above example the serial port used is ```/dev/ttyUSB0``` but on Windows it will be something like ```COM3```. 

### What's next
* [Read and set network information](Read and set network information)
* [Work with devices on the network](Work with devices on the network)
* [Receive network events](Receive network events)
