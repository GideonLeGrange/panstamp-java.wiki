# Getting the API

I recommend using the Maven artifact from Maven Central, but you can also clone the repository, or download the source as a .zip or .tar.gz file from [Releases](https://github.com/GideonLeGrange/panstamp-java/releases)

## Clone from GitHub

You can clone the panstamp-java repository from GitHub.

```bash
git clone https://github.com/GideonLeGrange/panstamp-java
```

And then you can compile it using Maven

```bash
mvn clean install
```

## Using Maven Central

Add the dependency below to your pom.xml to use the artifact from Maven Central:

```xml
<dependency>
  <groupId>me.legrange</groupId>
  <artifactId>panstamp-java</artifactId>
  <version>1.0</version>
</dependency>
```

Make sure the ```version``` tag contains the latsest release version.

# What next

* [Learn how to use the library](How to use the library)