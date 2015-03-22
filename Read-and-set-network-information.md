The network settings associated with the panStamp network can be read and changed by using get and set methods on the ```Network``` object.

This example shows how to read network settings, once again assuming our network instance is called ```nw```:

```java
System.out.println("Network settings:");
System.out.printf("Frequency channel: %d\n", nw.getChannel());
System.out.printf("Network ID: %04x\n", nw.getNetworkId());
System.out.printf("Device address: %d\n", nw.getDeviceAddress());
```

These settings can also be changed. Here is an example of changing the network ID for the panStamp network:

```java
nw.setNetworkId(0x1234);
```

Other settings are manipulated in a similar fashion, and reading the API JavaDoc should be sufficient to understand those. 
	
### What's next
* [Work with devices on the network](Work with devices on the network)
* [Receive network events](Receive network events)