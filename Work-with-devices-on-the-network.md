For a panStamp network to be useful, there must be some panStamp wireless nodes connected to the network. The representations for these nodes can be used by working with ```PanStamp``` object instances. 

We can find out what panStamp devices are currently known to the network. Assuming we have a connected panStamp network ```nw```, we can get the list of devices and print the address for each:

```java

List<PanStamp> devices = nw.getDevices();
for (PanStamp device : devices) {
   System.out.printf("panStamp with address %d is on the network\n", device.getAddress(), device.getName());
}
```

If we want to know if a single device is on the network, we can query the gateway with the address of the device:

```java
boolean hasIt = nw.hasDevice(5);
System.out.printf("Do we have device #5? %s\n", (hasIt ? "yes" : "no"));
```

If we know that a device exists on the network, we can retrieve the ```PanStamp``` instance for it by it's address:
```java
PanStamp dev = nw.getDevice(5);
```
### What's next
* [Receive network events](Receive network events)
* [Read and set device information](Read and set device information)
* [Work with registers](Work with registers)
