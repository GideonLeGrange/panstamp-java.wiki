For application developers, endpoints are most likely going to be the most directly useful and important constructs. An ```Endpoint``` is a programmer friendly interface on top of ```Register``` that adds meta data from the panStamp device defintions, allowing us to access endpoints by name, associate units with values, convert and scale data to match the units, and read and set values using convenient types. 

Unlike the other three classes in the hierarchy (```Network```, ```PanStamp``` and ```Register```), ```Endpoint``` is an interface, with several implementations. 

In [this](Working with a register) section we saw how to find or receive endpoints. 

# Get endpoint information 

We can retrieve the name, type and units (if any) of an endpoint like this:

```java
    String name = ep.getName();
    Endpoint.Type type = ep.getType();
    List<String> units = ep.getUnits();
```

All of these properties are defined by the device definition, and are read-only. 

# Read and set endpoint value

We can test if an endpoint has a value set by using ```hasValue```:

```java```
  boolean hasData = ep.hasValue();
```

The value for an endpoint can be retrieved in two ways - using ```getValue()``` or ```getValue(unit: String)```, where ```unit``` is the name of the unit in which the value is expected. 

Endpoints are generically typed, so developers can write type-safe code without casting. 

So if we know the "Temperature" endpoint on a register is a double, and we have a unit of "C" for temperature, we can do this:

```java
 	Endpoint<Double> ep = reg.getEndpoint("Temperature");
	double temp = ep.getValue("C");
``` 

If we work with an endpoint where there is no unit (or one unit), there is no need to use the unit when calling ```getValue()```:

```java
  Double value = ep.getValue();
```

Setting endpoint values work as expected, by using ```setValue()```, with or without units. Let's say we have an endpoint which switches a light on and off:

```java
    Endpoint<Boolean> light0 = reg.getEndpoint("Light switch");
    light0.setValue(true); // switch the light on
```

Or a volume control which works with either decibels (dB) or percent (%):

```java
    Endpoint<Double> volume = reg.getEndpoint("Volume");
    volume.setValue("%", 50.0); // set volume to 50%
```

# Handling register events

It is possible to attach a listener interface to an ```Endpoint``` to receive notification of endpoint events. The endpoint will call it's event handlers when a value is received from the network for the endpoint.

Note that like ```Endpoint```, ```EndpointListener``` is typed. 

The following examples shows how to implement EndpointListener to receive this event:

```java
    ep.addListener(new EndpointListener<Boolean>() {

        @Override
        public void valueReceived(Endpoint<Boolean> ep, Boolean value) {
            System.out.printf("Light was switched %s\n", value ? "on" : "off");
        }
    }
    );
```

## Convenience class

For completeness sake, we provide a convenience implementation of ```EndpointListener```, called ```AbstractEndpointListener```.