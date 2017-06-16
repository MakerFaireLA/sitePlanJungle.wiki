## Basic sitePlanJungle (SPJ) Architecture
* SPJ is largely written in JavaScript
* Server runs under Node (v6.9.2) with packages managed by npm.
* Client packages are provided by free CDN services.
* Client and server communicate in real time through a couple socket.io channels.
* Client code uses considerable jQuery for tile handling.  (A 'tile' is the name we use for the manipulable object in the SPJ GUI.)
* The client command terminal relays to a parser.  That parser is generated at compile time by the pegjs compiler from the `user_command_grammar.pegjs` source file.

## Known functional deployments:
1.  Client and server on a 2015 MacBook Pro with Node v6.9.2, mongod v3.2.11
1.  Heroku (free plan) with the mLab MongoDB add-on also makes a viable server

## Things you will need in order to get your install working
* A working MongoDB installation.
* A `.env` file with entries that point the server to a running instance of that MongoDB installation.  That `.env` file must have entries with appropriately filled in right hand sides.
    * `MONGODB_URI=mongodb://localhost:27017/sitePlanJungle`
    * `MONGODB_COLLECTION=testbed`
* Start up your server (e.g. `> node server.js`).
* point your browser at `http://localhost:8080`

## Things that are still hard-coded and shouldn't be
* The URL of the background image file

