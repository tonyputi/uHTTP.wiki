uREST is a simple class that provide an elegant interface to access to any Arduino PIN via REST-Like call trought your web browser.

###### uREST API ######

Create uREST object

`uREST resource = uREST(uint8_t *pin);`

Process uREST request

`resource.process(EthernetClient client);`