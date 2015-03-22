It is possible to attach a listener interface to a ```Network``` to receive notification of network events. The network will call it's event handlers for in the following cases:

* A new panStamp device is detected in the network
* A panStamp device was removed from the network

The following example shows how to implement the ```NetworkListener``` interface to receive network updates:

```java
@Override
public void deviceDetected(Network gw, PanStamp dev) {
    System.out.printf("Device with address %d added to network", dev.getAddress());
}

@Override
public void deviceRemoved(Network gw, PanStamp dev) {
    System.out.printf("Device with address %d removed to network", dev.getAddress());
}
```

The ```deviceDetected()``` method is called when a new device is detected (usually when a previously unknown panStamp device sends a message to the network). The ```deviceRemoved()``` method is called when a device is removed by the application.

Obviously real application logic will be more interesting and complex.

### Convenience class

Because the it is quite possible that developers may only be interested in implementing one of the available interface methods, we provide a simple convenience class implementation of ```NetworkListener``` that can be extended. The user can then only override the method they're interested in. Simply subclass ```AbstractNetworkListener``` and override ```deviceDetected()```:

```java
   nw.addListener(new AbstractNetworkListener() {

        @Override
        public void deviceDetected(Network gw, PanStamp dev) {
            System.out.printf("Device with address %d added to network", dev.getAddress());
        }
        
    });
```

### What's next
* [Read and set device information](Read and set device information)
* [Work with registers](Work with registers)

