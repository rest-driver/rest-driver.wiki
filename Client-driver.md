The rest-client-driver is a library which simulates a RESTful service.  You can set expectations on the HTTP requests you want to receive during a test.

## Maven dependency

```xml
        <dependency>
            <groupId>com.github.rest-driver</groupId>
            <artifactId>rest-client-driver</artifactId>
            <!-- look at main wiki page to find the latest version -->
            <version>X.X.X</version>
            <scope>test</scope>
        </dependency>
```

## Example uses

We use JUnit's `@Rule` annotation to add the client-driver to a test.

```java
    @Rule
    public ClientDriverRule driver = new ClientDriverRule();
```

The driver will have all expectations cleared before each test. In your test you can add expectations to the driver:

```java
    driver.addExpectation(new ClientDriverRequest("/blah"), new ClientDriverResponse("").withStatus(404));
```

At present the expectations are matched without considering the order and one expectation must be added for each URL that is called.

At the end of each test the driver checks whether there were any requests made that it wasn't expecting or whether any of the requests it did expect were unfulfilled. If there is any discrepancy it throws an instance of `ClientDriverFailedExpectationException`.