Device definitions are typically provided by XML definition files which are parsed and used to supplement what is known about a panStamp node, it's registers and endpoints. As such, device definitions are key to the panStamp system, since without them, a server application will not know what the data sent and received by an device means. 

By default the library uses a copy of the public XML definitions (downloaded from [here](https://github.com/panStamp/panstamp/tree/master/devices)) which is loaded from the panstamp-java jar file using the Java class loader. This implementation is default so that new developers can use the standard panStamp sketches without having to worry about providing XML definitions. It is, however, not ideal for the following reasons:

* The definitions are not necessarily up to date with what is in the public repository (since they are stored in the jar)
* Definitions for user written sketches aren't in the jar. 
* Developers may not want to use XML definitions, but may prefer some other format. 

To avoid these problems, and to allow developers to write useful applications, it is possible to use specialised mechanisms provided for loading XML definitions, or to write your own loading mechanisms. It is also possible to implement device definitions in a way that does not require XML at all. 

# Using specialised XML loaders
The XML implementation of the ```DeviceLibrary``` is called ```XmlDeviceDefinition```, and the following implementations are provided:
* ```ClassLoaderLibrary``` - Loads XML device definitions using the Java class loader. This is the default implementation used if the user does not supply a device library. 
* ```FileLibrary``` - Loads XML device defintions from files in a directory. 
* ```HttpLibrary``` - Loads XML device defintions from a web site. :warning: This implementation does not cache definitions to local disc, and is not efficient.

