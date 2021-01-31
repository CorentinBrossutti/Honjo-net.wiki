a## This is the home of the honjo-net wiki.
The following sections will show important topics.

# Application architecture
Any application using the framework must be built using a client/server architecture.
Both sides will use honjo-net.network but the tools and the reasoning behind the code will differ.

First and foremost, the server must be built to accept connections and handle transactions and incoming data. You can create your own server with listeners and building clients based upon honjo-net.network but this is unncessary and time-consuming. I instead advise you to build an extension based upon my already existing server foundation.
### Server foundation
Honjo server is an executable based on honjo-net.network which will take care of handling clients for you. In order to implement your application logic you will need to build an extension around the server. [See the page on creating your own server extension](https://github.com/Reymmer/honjo-net/wiki/Creating-your-own-server-extension). **This is crucial**.

***

### Client usage
Once you have your server running and at least the basic setup of your extension ready, you can connect your clients.
A client object represents your side of the transmission, so yes, even server-side, you will handle objects called _Client_.

**_Client_ objects are NOT REFLECTIVE**, meaning every change on the object, for example binding actions to events, is not reflected on the other side. There is an exception for synchronized properties.
For that, you just have to create your client object like that:

`Client c = new Client(ip, protocol, port);`

Do note that for now only TCP is available as protocol. UDP was supposed to be implemented but the framework would have structure issues with it. Example to connect to localhost on port 5100:

`Client c = new Client(IPAddress.Loopback, Protocol.TCP, 5100);`

Your client will automatically attempt connection to the server. If successful, an handshake will take place during which both sides will setup an encrypted connection and the server will dispatch informations to the client (its id on the server for the example). You can use

`c.OnConnectionSetup += <your event handler as lambda or delegate>`

to bind one or more actions when the handshake is done and the connection is fully ready.
Do note that packets sent during the handshake are queued and sent only after the handshake is done.
For more informations on basic client usage see {TODO redirection -> client}

***

### Packets
A packet is an object which is sent over network and structured with identifiers:

- A header : Gives informations on the **nature** of the packet. OK=sending, ACK=acknowledging reception, WAUTH=wrong auth, etc. This does not identify the packet, only the intent behind it. 

  The header is a sbyte, negative values are for errors (WAUTH, MALFORMED) and positive values for informations (ACK, YES, NO...)

  The _Packet_ class contains a lot of generic headers which will cover pretty much anything you'll want. Please see [the wiki page on headers](https://github.com/Reymmer/honjo-net/wiki/Packet-headers) if you wish to add new headers.


- An ID : Gives a broad idea about what the packet is about. In the case of nature, an example of ID would be "TREE".
The _Packet_ class contains, as constants, different generic IDs that you **SHOULD NOT USE**. Please see [the wiki page on IDs](https://github.com/Reymmer/honjo-net/wiki/Packet-IDs) to see how to add new IDs.

- A specifier : Gives a much more specific idea about the subject of the packet. In the case of nature, an example of specifier would be "OAK". You can put anything there from 0 to 255 (this is a byte).

Example of the identifiers of a packet that the server dispatches to give its PGP public key to the client :
- Header: OK (0) ; the packet is sent without further intent.

- ID: AUTH_ID (1) ; this is a packet about authentication

- Specifier: DISPATCH_SERVER_PKEY (0) ; the server dispatches its PGP public key

A packet has also much more than just identifiers, but on the home page we'll end the section by seeing the content of a packet, which is basically its payload. 

The contents of a packet is an array of objects and can contain anything in any proportion (do note, though, that a packet cannot exceed 16 Mb of data. This is arbitrary and I can change it but if you have packets of superior size then you should split them). In the case of the above packet, its contents are :

- Contents[0] -> An array of byte of size 255 ; the PGP public key.
- Contents[1] -> A DateTime ; a timestamp specifying the exact creation time of the key.

To sum it up, let's create a packet:

`Packet p = new Packet(Packet.OK_HEADER, MY_COOL_ID, MY_COOL_SPECIFIER, myContent1, myContent2, myContentN);`

For more information regarding packets, see [the wiki page on packets](https://github.com/Reymmer/honjo-net/wiki/Packets).

***

### Sending data
To send data, you must have a client, and, well, data to send (a packet). This is as simple as that:

```
Packet p = new Packet(Packet.OK_HEADER, MY_COOL_ID, MY_COOL_SPECIFIER, myContent1, myContent2, myContentN);
myClient.Send(p);
```
You can also specify a serialization, an encryption and/or a compression. If you do not the current settings of the transmission will be used. These settings are client-specific and you can change them to avoid having to specify them at each _Send_ instruction. By default, of course, those settings will be the same as the global default settings in the _Client_ class.

For more information, see [the wiki page on transmission settings](https://github.com/Reymmer/honjo-net/wiki/Transmission-settings).

***

### Handling events
Both sides base themselves upon events to handle transmission. These events are called by the framework with sets of arguments. The most important are:

- The `client.OnDataReception` event, which calls a (_Client_, _Packet_) delegate. The event is called every time this client receives data (a packet) ; thus you can bind actions for every packet for specific clients (or all if you bind the action to all of your clients)

- The `client.OnDataSent` event, which then again calls a (_Client_, _Packet_) delegate. This event is called for every packet this client sends to the other side

- The `client.OnDisconnection` event, which calls a (_Client_, _bool_) delegate. This event is called when the client disconnects. The boolean is set to true if the disconnection was normal and expected (the client left) or to false if, for instance, the connection dropped.

For a full list and description about client events, see [the wiki page on client events](https://github.com/Reymmer/honjo-net/wiki/Client-events).

More precise events regarding data reception are available and are recommended, namely the `client.OnReception(id, specifier, receiver)` which allows you to bind a lambda/delegate to a specific couple of id/specifier (see above section on packets) for this client only.

There is also more broader events for data reception in the _ReceptionProc_ class which allows you to bind methods for a given couple of id and specifier for all clients (even those not connected to your application), like this

`ReceptionProc.Put(id, specifier, receiver)`
# Transmission settings
Transmission settings include serialization, compression and encryption. They are very important and you can change them and create new ones (not with Unity) to change the way data is handled within the framework.

There is a [full detailed wiki page on transmission settings](https://github.com/Reymmer/honjo-net/wiki/Transmission-settings).
### Serialization
Serialization defines the way data and packets are decomposed into bytes to be sent over network and reconstructed on the other side. 

This is very important and a change in the serialization method can mean the difference between a slow and laggy application and a dynamic and fast one. By default, protobuf-net is used.

See [the wiki page on serialization](https://github.com/Reymmer/honjo-net/wiki/Serialization) for more detailed information.
### Compression
Compression defines the way data is compressed to take less space both on disk (if you happen to register it on disk, such is the case with packet exchange logs) or when sending it over network. Compression presents the advantage of reducing, sometimes drastically, the size of data. This can be very useful if you're sending large chunks of data or you expect slow network connections. However, the need to compress/decompress data can put a strain on the server and potentially slow down the sytem.

In most cases, compression is used for some large packets only. By default, and if you do not specify any, no compression is used.

See {TODO compression page} for more detailed information.
### Encryption
Encryption defines the way data is encrypted when sent over network. This can be either non-existent or crucial depending on the application. The framework already implements a very SSL-like solution, which goes like this:

1. The server generates its PGP (RSA 2048) public/private key pair and sends the public key to the client.

2. The client receives it, generates its own pair and sends its public key to the server.

3. The server generates a symmetric key (AES 256) and sends it to the client, encrypted using the clients' public key.

4. The client decrypts the symmetric key using its private key and both sides use the symmetric key.

By default, **every packet** is entirely encrypted to ensure privacy except, of course, the public keys. This can however be unnecessary in which case you'll just do `myClient.DefaultSymEncryption = EncryptionBase.NONE` after the connection is setup. You can still choose to encrypt packets case-by-case, the keys are still stored.

Do note, that for added security, sensitive data such as passwords should not be sent clear but using a _CryptObj_ which is a class in the Crypt library. A crypt obj is basically a small object, typically a password that will be encrypted asymmetrically on its own and sent encrypted within a packet. See [this section on CryptObj](https://github.com/Reymmer/honjo-net/wiki/The-framework-and-security#cryptobj-cryptstring-encapsulation-and-decapsulation) for more information on this. It doesn't work for large sizes since you can't send more than 255 bytes of data asymmetrically-encrypted, in which case you can just split it and send it as an array of seperate _CryptObj_.

See {TODO page encryption} for detailed information.