We need to open the serial port and talk to the modem sketch running on the locally connected panStamp (usually a panStick USB device with a panStamp plugged in). 

```java
        Network nw = Network.createSerial("/dev/ttyUSB0", 38400);
        // Do things with the network 
        // close when done 
        nw.close();
```

In the above example the serial port used is ```/dev/ttyUSB0``` but on Windows it will be something like ```COM3```. 