#How to get the REST-driver

I'm sure you're wondering how to use this library to test your own code.

## Maven central (not yet)

At the moment, we are working to make the REST-driver available in maven central.  Until this is done, we have made a Maven repository available at [[http://rest-driver.github.com/maven]].  You can use it by adding the following to your `pom.xml`:

```xml
<repositories>
  <repository>
    <id>rest-driver</id>
    <url>http://rest-driver.github.com/maven</url>
  </repository>
</repositories>
```

Of course you can also use the latest version by downloading the source from [[https://github.com/rest-driver/rest-driver/downloads]] and running `mvn clean install`