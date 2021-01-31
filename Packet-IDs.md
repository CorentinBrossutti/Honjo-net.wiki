A packet id is a byte used to identify the broad intent behind a packet. They are mostly used to bind reception to certain types of packet.
## Default IDs
The packet class contains default IDs used by the framework. **You should NOT use those IDs**, as they are used for the internal behaviour of the framework. Here is a list of all the framework-reserved IDs specified as contants in the Packet class :

- ADMIN_ID (0) : ID used for administration operations. Albeit the framework at its core does not really use it, the honjo server uses it for native administration operations (such as dispatching connected clients, properties, etc.). See [the PacketOperations.cs file for an ample definition of such operations](https://github.com/Reymmer/honjo-net/blob/master/Framework.Desktop/Server/PacketOperations.cs).

- AUTH_ID (1) : ID used for authentication operations, such as dispatching public keys, symmetric key, asking for admin rights... Packets with this ID are the only type to be processed before registering the reception. That is, while you can bind reception methods to packets with this ID, the framework will have processed them in any case before anything else.

  For more informations on authentication and security see [the wiki page on security](https://github.com/Reymmer/honjo-net/wiki/The-framework-and-security).

- SYNC_ID (2) : ID used for synchronisation operations. This ID is especially used by the _ClientPropertyManager_ of a Client to handle synchronised properties. For more information, see {TODO client properties}

- SYS_ID (byte.MaxValue => 255) : ID used for system-wise operations, that is native operations that neither qualifies as administration, authentication or synchronisation. Such ID is used for ping operations, etc.

Again, do not use these IDs.
## Creating your own IDs
Creating your own IDs is done pretty much the same way as creating your own headers. That is...
### Use constants
For the sake of good coding practice, do not use magic values and instead use constants, preferably in a dedicated class.
### Make sure they are free
Very much the same way as for headers, there is a field in the Packet class called `Packet.FIRST_AVAILABLE_ID` which you should use for your ids. Since in future versions the framework may reserve more ids, using this constant allows you to not have to redefine them with those updates. Example of the definition of a new ID :
```
byte DO_SOMETHING_ID = Packet.FIRST_AVAILABLE_ID;
byte DO_SOMETHING_ELSE_ID = Packet.FIRST_AVAILABLE_ID + 1;
```
You still have to make sure your IDs do not reach 255 so as to not coincide with SYS_ID.

If you have several server extensions/application using new IDs, you have to make sure they do not overlap. While wrong headers will not break your application (unless you rely heavily on them which can be the case), wrong ids can really mess with data handling.