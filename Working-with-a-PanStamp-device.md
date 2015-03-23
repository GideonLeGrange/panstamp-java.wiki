The ```PanStamp``` object represents a panStamp wireless device. Instances of ```PanStamp``` objects are obtained by [retrieving them from a ```Network``` instance](Working with a Network#find devices in the network) or by [receiving them from an event](Working with a Network#Handling network events)


The most useful things to do with the ```PanStamp``` device object is to retrieve it's registers and to receive device events from it. However, for the developer's convenience, some of the more important device registers are unpacked and made available as get and set methods.

The device's name (which is set from the device definition) can also be retrieved.

This example shows how to read the panStamp's name, address, manufacturer ID and product ID, assuming the PanStamp object instance is called ```ps```:

This example shows how to read network settings, once again assuming our network instance is called ```nw```:

```java
System.out.printf("PanStamp name: %s\n", ps.getName());
System.out.printf("PanStamp address: %d\n", ps.getAddress());
System.out.printf("PanStamp manufacturer ID: %d\n", ps.getManufacturerId());
System.out.printf("PanStamp product ID: %d\n", ps.getProductId());
```

Some of these settings can also be changed. Here is an example of changing the device's address:

```java
ps.setAddress(11);
```

Other settings are manipulated in a similar fashion, and reading the API JavaDoc should be sufficient to understand those. 
	
### What's next
* [Receive device events](Receive device events)