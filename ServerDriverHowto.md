#rest-server-driver

The rest-server-driver is a library which enables _low-cost_, _fluent_ and _readable_ acceptance tests of your RESTful service.  At its heart it is an HTTP client with an extremely simple interface, and a lot of Hamcrest matchers to help you verify that you get the response you are expecting.

## Maven dependency

```xml
        <dependency>
            <groupId>com.github.rest-driver</groupId>
            <artifactId>rest-server-driver</artifactId>
            <version>1.0.0</version>
            <scope>test</scope>
        </dependency>
```

## Example uses

Assuming that your service is up and running at `BASE_URL`:

```java
    @Test
    public void getJsonResponseReturns200WithCorrectHeadersAndContent() {

        Response response = get(BASE_URL + "/things/5", header("Accept", "application/json"));

        assertThat(response, hasStatusCode(200));
        assertThat(response, hasHeaderWithValue("Content-Type", equalTo("application/json")));
        assertThat(response.asJson(), hasJsonValue("id", equalTo(5)));
    }

```