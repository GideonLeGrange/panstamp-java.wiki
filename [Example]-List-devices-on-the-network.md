We can find out what panStamp devices are currently known to the network. Assuming we have a connected panStamp network ```nw```, we can get the list of devices and print the address for each:

```java

List<PanStamp> devices = nw.getDevices();
for (PanStamp device : devices) {
   System.out.printf("panStamp with address %d is on the network\n", device.getAddress(), device.getName());
}
```