#Roadmap

### 1.0.1

- Allow PUT and POST without body (issue #15)
- SLF4J Woes (junk to stdout) (issue #13)

### 1.0.2

- Single arg headers (ie "name: value" instead of "name","value") (issue #16)
- Dependency scope was wrong for client-driver in server-driver's pom (issue #24)

### 1.0.3

- rest-server-driver does not follow 3xx redirects now (issue #29)

### 1.0.4

- HTTP headers' fields are treated as case-insensitive as per http://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html#sec4.2 (issue #26)
- Client-driver tests now use hamcrest & mockito (issue #17)
- Extract single headers from responses (issue #27)

### 1.0.5

- HasStatusCode matcher no longer includes details of the response body (issue #23)
- asXml helper method required a String, now can also accept a Response (issue #33)
- toString() method of DefaultResponse class now displays a more HTTP-like output. Existing output is available via the toCompactString() method (issue #25)

### 1.0.6

- Wider variety of hasJsonValue types supported (bool, null, double) (issue #4)
- Fix some UTF-8 problem with the LICENSE file which was sometimes causing incorrect file headers (no issue#)
- Remove in-code references to http-test-bench (old client-driver project name) (issue #11)

### 1.0.7

- Client-driver now supports creating an empty response directly (issue #36)
- A Url class is provided in the server-driver to to aid creation of urls (issue #31)
- JUnit ```@Rule``` support for the client-driver, streamlining the use of the client-driver (issue #22)

### 1.0.8

- Server-driver support for matching dates (issue #28)

### 1.1.0

- ClientDriver JUnit rule now allows deprecation of old ClientDriverUnitTest (issue #22)
- JSONpath support (issue #32)
- Many and varied tidyups and extra tests
- Autoamtic updating of wiki pages post-release (issue #37)

### 1.1.1

- Url class is no longer final and can be used as intended (issue #42)
- ClientDriver will now allow users to specify a port to run on (issue #2)
- hasJsonPath matcher allows checking for the existence of a result rather than always having to assert on the content (issue #43)

### 1.1.2

- support for HEAD in client-driver (#20)
- proxy support in server-driver (#44)
- bug fix for NPE in HasJsonPath matcher (#47)

### 1.1.3

- support for HEAD in server-driver (#20)
- added Response#asText() (issue #53)
- allow users to specify the number of times they want a request to match (issue #45)

### 1.1.4

- static methods for constructing client-driver requests and responses (#51)
- default status code for empty response changed to 204 (#59)
- response body reading will use given content-encoding and default to UTF-8 only if nothing else is present (#58)

### 1.1.5

- a dependency updating and tweaking release

### 1.1.6

- client driver rule can be used on a specified port (#64)

Upcoming work is [here](https://github.com/rest-driver/rest-driver/issues). 