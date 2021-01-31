Every client has events to which you can bind actions. Here is a list of all the client events so far :
### The OnDataReception event
Takes a (_Client_, _Packet_) delegate. It is called when the client you bound it to receives data. See [this section on data reception](https://github.com/Reymmer/honjo-net/wiki/Handling-data-reception#for-a-single-client-and-all-packets) for more informations.
### The OnDataSent event
Takes a (_Client_, _Packet_) delegate. It is called when the client you bound it to sends data (a packet). The first argument is obviously the client sending the data and the second is the data sent.
### The OnUnexpectedDisconnection event
Takes a (_Client_) delegate. It is called when the client you bound it to disconnects unexpectedly.
### The OnDisconnection event
Takes a (_Client_, _bool_) delegate. It is called when the client you bound it to disconnects. The second argument is true if the disconnection was expected or false otherwise.
### The OnConnectionSetup event
Takes a (_Client_) delegate. It is called when the client/server handshake is done for the client you bound it to and the client is fully setup and ready to use.
### The OnFullRightsGranted event
Takes a (_Client_) delegate. It is called when the client you bound it to is granted full rights to perform administration operations. See {TODO security} for more informations.
### The OnPgpKeySwapped event
Kept for legacy and shouldn't be used.