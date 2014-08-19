#### uREST ####
uREST sketch provide an elegant way to parse and process a REST call from any browser of any device that support HTML5.

Here available method supported by the sketch.

METHOD | URI            | DESCRIPTION
------ | -------------- | --------------------------------------------
GET    | /digital/      | Return all digital pin configuration/values
GET    | /digital/{PIN} | Return specified digital pin configuration/value
POST   | /digital/{PIN} | Set configuration/value for specified digital pin
GET    | /analog/       | Return all analog pin configuration/values
GET    | /analog/{PIN}  | Return specified analog pin configuration/values
POST   | /analog/{PIN}  | Set configuration/value for specified analog pin
GET    | /config/       | Return internal configuration
POST   | /config/       | Set internal configuration values

You can get pin value via curl

`curl http://192.168.0.20/digital/13`

You can set pin mode and value via curl:

`curl -X POST -d "mode=OUTPUT,value=HIGH" http://192.168.0.20/digital/13`
