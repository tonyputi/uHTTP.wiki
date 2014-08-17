Create and populating uHTTP object

`uHTTP *request = new uHTTP(EthernetClient client);`

Get requested method [GET|PUT|POST|PATCH|DELETE]

`request->method();`

Get requested uri

`request->uri();`

Get specified segment of requested uri

`request->uri(uint8_t segment);`

Get requested data.

`request->data();`

Get specified key from data.

`request->data(const char *key);`