uHTTP is a simple class that provide needed methods to access to any HTTP requests from any browser to your Arduino.

###### uHTTP API ######

Create and populating uHTTP object

`uHTTP request = uHTTP(EthernetClient client);`

Get requested method [GET|PUT|POST|PATCH|DELETE]

`request.method();`

Get requested uri

`request.uri();`

Get requested Authorization token

`request.auth();`

Get requested Origin header

`request.orig();`

Get specified segment of requested uri

`request.uri(uint8_t segment);`

Get requested data.

`request.data();`

Get specified key from data.

`request.data(const char *key);`

Send response.

`request.render(const __FlashStringHelper *status, const char *body);`