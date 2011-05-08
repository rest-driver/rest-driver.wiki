#rest-server-driver

The rest-server-driver is a library which enables _low-cost_, _fluent_ and _readable_ acceptance tests of your RESTful service.  At its heart it is an HTTP client with an extremely simple interface, and a lot of Hamcrest matchers to help you verify that you get the response you are expecting.

## Maven dependency

```xml
        <dependency>
            <groupId>com.github.rest-driver</groupId>
            <artifactId>rest-server-driver</artifactId>
            <!-- look at main wiki page to find the latest version -->
            <version>X.X.X</version>
            <scope>test</scope>
        </dependency>
```

We wrap all our dependencies' logging up in SLF4J, and include the slf4j-NOP appender to silence their output.  If you want to use slf4j at the same time as using the rest server driver then you will have to exclude our dependency on slf4j-nop. 

## Example uses

Assuming that your service is up and running at `BASE_URL`:

### Simple GETs

```java
    @Test
    public void getJsonResponse() {

        Response response = get(BASE_URL + "/things/5", header("Accept", "application/json"));

        // Hamcrest matcher for HTTP status code
        assertThat(response, hasStatusCode(200));

        // Hamcrest matchers for HTTP headers
        assertThat(response, hasHeaderWithValue("Content-Type", equalTo("application/json")));

        // Marshalling of response body, and Hamcrest matcher for JSON
        assertThat(response.asJson(), hasJsonValue("id", equalTo(5)));
    }
```

```java
    @Test
    public void getXmlResponse() {
        // optional syntax for gets and headers
        Response response = doGetOf(BASE_URL + "/things/5", header("Accept: application/xml"));

        // Marshalling of XML response body, and Hamcrest includes XPath matcher
        assertThat(response.asXml(), hasXpath("/root/id", equalTo(5)));
    }
```

All errors are wrapped as suitable subclasses of RuntimeException.

### POST, PUT


```java
    @Test
    public void postSomeJson() {

        String someJson = .......;

        Response response = post(BASE_URL + "/things", body(someJson, "application/json"));
        assertThat(response, hasStatusCode( 201 ));
    }
```


```java
    @Test
    public void putSomeData() {

        String someData = .......;

        // There are numerous aliases: put, putOf, doPutOf, putting - whatever sounds best to you
        Response response = doPutOf(BASE_URL + "/things", body(someData, "application/whatever"));
        assertThat(response, hasStatusCode( 204 ));
    }
```

### DELETE
```java
    @Test
    public void deleteThatResource() {
        Response response = delete(BASE_URL + "/things/100");
        assertThat(response, hasStatusCode( 204 ));
    }
```

### OPTIONS

```java
    @Test
    public void optionsShouldReturnGetAndDeleteButNotPutAndPost() {

        Response response = options(BASE_URL + "/things/100");

        assertThat(response, hasStatusCode(200));
        assertThat(response, hasHeader("Allow", containsString("GET")));
        assertThat(response, hasHeader("Allow", containsString("DELETE")));
        assertThat(response, hasHeader("Allow", not(containsString("PUT"))));
        assertThat(response, hasHeader("Allow", not(containsString("POST"))));
    }
```

## The Url class

Since version 1.0.7, We've provided a convenience class called `Url` for creating, ummm... your Urls.  Witness:

```java
    // http://localhost/c/?a=b  :)
    Url url = new Url("http://localhost").withPath("c/").withParam("a", "b");
```

The Url class escapes correctly in each part of the URL and can be passed into each of the HTTP methods instead of a String