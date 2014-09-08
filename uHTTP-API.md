uHTTP is a simple class that provide needed methods to access to any HTTP requests from any browser to your Arduino.

###### uHTTP API ######

Create and populating uHTTP object

`uHTTP request = uHTTP(EthernetClient client);`

Get requested method [OPTIONS|GET|HEAD|POST|PUT|PATCH|DELETE|TRACE|CONNECT]

`request.method();`

Get requested uri

`request.uri();`

Get specified segment from requested uri

`request.uri(uint8_t segment);`

Get requested query string

`request.data();`

Get specified variable from query string.

`request.data(const char *key);`

Get requested headers in a structure type Header

`request.header();`

Get specified header from struct

`request.header(uint8_t type);`

Get requested body.

`request.body();`