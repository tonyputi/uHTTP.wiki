# method() #

## Description ##
Get processed request method

## Syntax ##
`server.method();`

## Parameters ##
None

## Returns ##
integer number

## Example ##
```c
#include <SPI.h>
#include <Ethernet.h>
#include <uHTTP.h>

byte macaddr[6] = {0x00, 0x01, 0x02, 0x03, 0x04, 0x05};
byte ip4addr[4] = {192, 168, 0, 254};

uHTTP server = uHTTP(80);

void setup(){
    Ethernet.begin(macaddr, ip4addr);

    Serial.print(F("Starting uHTTP at "));
    Serial.print(Ethernet.localIP());
    Serial.println(":80");

    server.begin();
}

void loop(){
    EthernetClient response = server.available();
    if(response){
        switch(server.method()){
            case uHTTP_METHOD_GET:
                Serial.println(F("METHOD: GET"));
                break;
            case uHTTP_METHOD_POST:
                Serial.println(F("METHOD: POST"));
                break;
            case uHTTP_METHOD_PUT:
                Serial.println(F("METHOD: PUT"));
                break;
            case uHTTP_METHOD_DELETE:
                Serial.println(F("METHOD: DELETE"));
                break;
        }

        response.println("HTTP/1.1 200 OK");
        response.println("Content-Type: text/plain");
        response.println();
        response.println("Hello World!");
        response.stop();
    }
}
```