## Basic sitePlanJungle (SPJ) Architecture
* SPJ is largely written in JavaScript
* Server runs under Node (v6.9.2) with packages managed by npm.
* Client packages are provided by free CDN services.
* Client and server communicate in real time through a couple socket.io channels.
* Client code uses considerable jQuery for tile handling.  (A 'tile' is the name we use for the manipulable object in the SPJ GUI.)
* The client command terminal relays to a parser.  That parser is generated at compile time by the pegjs compiler from the `user_command_grammar.pegjs` source file.


## Known functional deployments:
* Client and server on a 2015 MacBook Pro with Node v6.9.2, mongod v3.2.11 and Chrome 58.0.yaddayadda
* Heroku (free plan) with the mLab MongoDB add-on

## 

## Things that are still hard-coded and shouldn't be
* The URL of the background image file

