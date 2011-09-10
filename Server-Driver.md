The rest-server-driver is a library which enables _low-cost_, _fluent_ and _readable_ acceptance tests of your RESTful service.  At its heart it is an HTTP client with an extremely simple interface, and a lot of Hamcrest matchers to help you verify that you get the response you are expecting.

*  [Maven dependency](#maven)  
*  [Example uses](#examples)  
  +  [Simple GETs](#examples-get) (with JSON and XML matching)
  +  [PUTs and POSTs](#examples-post-put)  
  +  [DELETE](#examples-delete)  
  +  [OPTIONS](#examples-options)  
*  [Url class](#url)
*  [Polling](#polling)

<a name="maven"/>
## Maven dependency

```xml
<dependency>
    <groupId>com.github.rest-driver</groupId>
    <artifactId>rest-server-driver</artifactId>
    <version>1.1.11</version>
    <scope>test</scope>
</dependency>
```

We wrap all our dependencies' logging up in SLF4J, and include the slf4j-NOP appender to silence their output.  If you want to use slf4j at the same time as using the rest server driver then you will have to exclude our dependency on slf4j-nop. 

<a name="examples"/>
## Example uses

Assuming that your service is up and running at `BASE_URL`:

<a name="examples-get"/>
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

    // or - using JsonPath
    assertThat(response.asJson(), hasJsonPath("$.id", equalTo(5)));

}
```

More information about jsonpath syntax: http://code.google.com/p/json-path/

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

<a name="examples-post-put"/>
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

<a name="examples-delete"/>
### DELETE
```java
@Test
public void deleteThatResource() {
    Response response = delete(BASE_URL + "/things/100");
    assertThat(response, hasStatusCode( 204 ));
}
```

<a name="examples-options"/>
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
<a name="url"/>
## The Url class

We've provided a convenience class called `Url`.  Witness:

```java
// http://localhost/c?a=b  :)
Url url = new Url("http://localhost").withPath("c").withParam("a", "b");
```

You don't have to be careful of trimming and chomping `/` between path segments.  We'll make sure there is one and only one.  We have provided many static helper methods to enable fluency in the rest-driver interfaces and in your tests.  So you can use it like this too:

```java
Reponse response = getOf( url("http://localhost").withPath("c").withParam("a", "b") );
```

The Url class escapes correctly in each part of the URL and can be passed into each of the HTTP methods instead of a String.  We recommend highly that you subclass Url and provide something semantically meaningful in your domain.  Anything may be passed to the `doGetOf` methods so long as it produces something sensible in response to `.toString()`.

<a name="polling"/>
## Polling

Lets say you PUT something onto a service, and you get back a `202: Accepted` ([ref](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.3)).  You want to verify that the resource is eventually created (at the location specified in the `Location` header of the 202 response, naturally!).  You have no choice in this situation but to set a time limit (say, 10 seconds), but you don't want to just sleep for 10 seconds because the test will always take a long time even if the service is super fast.  Enter polling:

```java
        Response putResponse = doPutOf(creationUrl, body(somthing, someContentType));
        assertThat(putResponse, hasStatusCode(202));

        Url checkUrl = url(putResponse.getHeader("location"));
        new Poller(times(10), every(1, TimeUnit.SECONDS)) {
            public void poll() {
                assertThat( get(checkUrl), hasStatusCode(200) );
            }
        };
```

This takes care of the sleeping and retrying for you, will exit quickly if your service is quick and will throw the correct `AssertionError` if the service does not respond quickly enough.  NB the call to `get(checkUrl)` *will* be retried multiple times, but of course GET is idempotent in your RESTful service, so that's cool.