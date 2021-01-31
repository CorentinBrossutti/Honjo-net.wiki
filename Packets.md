Packets are the main way to handle data in honjo-net. I advise you to check the [source code of the _Packet_ class on GitHub](https://github.com/Reymmer/honjo-net/blob/master/Framework.Desktop/Network/Packet.cs). It can slightly change depending on the version of the framework you're checking (Desktop, NSTD, Unity...)
## Identifiers
Indeed, as broadly specified on the home of the wiki, a packet is mainly recognised using 3 identifiers :

- A header : Gives informations on the **nature** of the packet. OK=sending, ACK=acknowledging reception, WAUTH=wrong auth, etc. This does not identify the packet, only the intent behind it. 

  The header is a sbyte, negative values are for errors (WAUTH, MALFORMED) and positive values for informations (ACK, YES, NO...)

  The _Packet_ class contains a lot of generic headers which will cover pretty much anything you'll want. Please see [the wiki page on packet headers](https://github.com/Reymmer/honjo-net/wiki/Packet-headers) if you wish to add new headers.


- An ID : Gives a broad idea about what the packet is about. In the case of nature, an example of ID would be "TREE".
The _Packet_ class contains, as constants, different generic IDs that you **SHOULD NOT USE**. Please see [the wiki page on IDs](https://github.com/Reymmer/honjo-net/wiki/Packet-IDs#creating-your-own-ids) to see how to add new ids.

- A specifier : Gives a much more specific idea about the subject of the packet. In the case of nature, an example of specifier would be "OAK". You can use anything there from 0 to 255 (this is a byte).

Example of the identifiers of a packet that the server dispatches to give its PGP public key to the client :
- Header: OK (0) ; the packet is sent without further intent.

- ID: AUTH_ID (1) ; this is a packet about authentication

- Specifier: DISPATCH_SERVER_PKEY (0) ; the server dispatches its PGP public key

Note, to avoid confusion, that albeit the specifier here is called DISPATCH_SERVER_PKEY (the name of the constant behind it) the specifier on its own does not give you that information. The couple (ID, Specifier) does.
## Contents of a packet
The contents of a packet is probably its most important part. This is the payload and it is the data which matters. To follow above example of nature, while the id and specifier would allow you to specify the type of vegetal we're talking about (an oak), the contents would be the wood itself. 

Consider this example which dispatches to a client the current number of players connected and theirs usernames. The packet, in this example as an ID of 7 and a specifier of 4 (this is arbitrary). The data of the packet is as follows :
```
header: 0 (OK)
id: 7 (PLAYER_INFO_ID)
specifier: 4 (DISPATCH_PLAYERS_SPEC)
contents: 
[
0 => int 5,
1 => array(5)
    [
        0 => string "reymmer",
        1 => string "batman",
        2 => string "chknorris",
        3 => string "pacificsound3003",
        4 => string "rwagner"
    ]
]
```
We can see that while the identifiers are very important to know what we're talking about, the most important is still the contents of the packet.
### Defining the contents of a packet
The contents of a packet are defined when the packet is constructed, consider this example :

`Packet p = new Packet(Packet.OK_HEADER, PLAYER_INFO_ID, DISPATCH_PLAYERS_SPEC, players.Length, playerNames.ToArray())`

This is a sample of how the packet for the above example of players would be created. Alternatively, you can also use the method SetContentsArray(object[]) to set the contents of a packet after it has been created. You shouldn't have to use it since packets are supposed to be single-use, immutable objects.
### Retrieving the contents of a packet
Nothing more simple. Just use `myPacket.Get(contentIndex)` or `myPacket[contentIndex]` which will return the content at the given index. 

Do note, however, that will return an _object_ and you will have to cast it. This is unavoidable if you use the bracket indexer like `myPacket[contentIndex]` but to avoid a cast yourself you can use `myPacket.Get<expectedType>(contentIndex)` which using a generic type will return the expected type.

In the above example using `myPacket.Get(0)` would return an object which is in fact an int of value 5, and using `myPacket.Get(1)` would return an object which is an array of size 5 of strings as shown two sections above.
## Checking the contents of a packet
In many case you want your packet to have the type of contents that you would expect. This should always be the case if your application is well designed and structured but one is never safe from a clever would-be hacker who will send gibberish in order to wreak havoc on your server extension. Even though the framework isolates such errors so that exceptions won't crash your entire application, this can still be terribly annoying.

To make sure your packets are legitimate and contain valid arguments, at least type-wise, the framework gives you several tools.
### Checking the type directly
Consider this :

`if(p.Get(0) is string)`

This is pretty basic but this is entirely possible. There is better methods however.
### Using OfType methods
OfType methods are extension methods located in the [the PacketProc.cs file](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Network/PacketProc.cs#L144). They give better tools to check your types. See for yourself :

`if(packet.OfType(true, typeof(string), typeof(int), typeof(double))`

The method returns true if, in order, the given types and the packet content types match. In this instance, it will return true if the contents of the packet are : string, int, double in this order. If the packet contains more than 3 contents, then only the first 3 will be checked. If it has less, then the contents are considered invalid.

The first argument of the OfType method, called skipNull is there to know whether contents equal to null are to be skipped and considered as valid or not.

NB : You can also use OfType like `if(ReceptionProc.OfType(packet, true, typeof(string), ...))` but since this is an extension method there's no need to use it like a static one.
### The best of the best: packet content interpolation
In the above examples even though you knew whether the types of the contents of your packet were alright, you still needed to get them as usual. 

Packet content interpolation is powerful in that it allows you at once to check the types of your contents and to cast them into temporary objects to be used with the right types. See for yourself, using the example of a packet expected to have string, int, double contents :
```
if(packet.OfType(out string s, out int i, out double d, false))
    this.myString = s;
    ...
```
You can see here that the method takes not types, but out arguments. In this case, I'm passing it inline variables. The types will be checked as usual and the method will return false if they do not match, same as above. 

But the difference is that in the code following this statement, you will have a variable s containing the first content of the packet as a string, a variable i containing the second one as an int, and a double d containing the third content as a double. No need then to get them again and to cast them again.

This powerful method allows you at the same time to check your types and to use the contents as separate variables of the expected type. Note however that this method only works for up to a content size of 8, as I did not define more. Ask me if you want me too add more but having even 8 contents is pretty unusual.
## Other useful fields
Aside from the identifiers and the contents of a packet, other fields in the class can prove useful.
### The designation
The designation is a string which sums up the use of the packet. This is entirely optional and is mainly used if you check the exchange logs or if using a tool to view exchanges.
### The creation time
The creation time is a _DateTime_ field and registers at which time the packet was created (constructed).
### The server interception time
This is a _DateTime_ field and it registers at which time the packet was received and processed by the server.
## Static fields and constants
The packet class also contains a lot of static fields and constants
### Headers
The packet class contains a lot of pre-made headers. Negative headers are used to specify an error or an unexpected behaviour on a packet while positive headers signal an information. The most useful headers are :

- OK_HEADER : Signals nothing in particular, the packet is sent as usual functioning of the application.

- ACK_HEADER : Signals that the packet, while still being able to contain information, is sent at least partially to acknowledge the reception of previously sent information by the other side.

- PACKET_MALFORMED_HEADER : Signals that a previously sent packet was malformed or lacked required information.

- AUTH_DENIED_HEADER : The client tried to access data or perform an action he is not allowed to.

See [the wiki page on headers](https://github.com/Reymmer/honjo-net/wiki/Packet-headers) for more information on headers and theirs values, as well as how to properly create your own.
### IDs
The packet class contains some pre-made IDs that you **SHOULD NOT** use. They are IDs used natively by the framework to handle authentication, synchronisation, administration, etc. You should always create your own IDs. To properly create them, see [the wiki page on packet IDs](https://github.com/Reymmer/honjo-net/wiki/Packet-IDs#creating-your-own-ids).
## Handling packets
Packets need to be bound using theirs identifiers in order for you to handle them when received. See [the wiki page on handling data reception](https://github.com/Reymmer/honjo-net/wiki/Handling-data-reception) to see how to handle their reception.
## Sending packets
Once you heave created a packet and if you have a client, you can then send it very easily, like that :
```
Packet p = ...;
myClient.Send(p);
```
There is additional arguments you can specify when sending a packet. For more informations, see {TODO sending data} and [the page on transmission settings](https://github.com/Reymmer/honjo-net/wiki/Transmission-settings).