Handling data reception is one of the most important part of using the framework correctly. Honjo-net allows you to forget about the tedious network setup and data structuring to focus on your own application logic, and you only have to tell it what you want to send, what you expect, and how you process what you receive ; that is, in its most basic form.

Handling data reception is very simple at its core ; you're just binding events depending on the type of data received.
Here is a guideline.
## Have a solid data structure
This is 50% of the work. You have a conversation between your client and your server and some informations are exchanged. One of the most important facet of a conversation is the ability to structure the conversation. In honjo-net the structure of the conversation (the transmission) is assured by the identifiers of packets.
### Have your packets carry one information only
By that I do mean have single-content packets only. But the same packet should not be used in different contexts.
### Have your packets clearly identified
Try to not have obscure packets or several types of packets for the same thing.
### Have your packets hierarchically identified
I'm quite guilty of that myself. Let me display a bad example :
```
ACCOUNTS_ID --- SHOW_ACCOUNTS_SPEC
            |-- DELETE_ACCOUNT_SPEC

DATABASE_ID --- QUERY_SPEC
            |-- CREATE_ACCOUNT_SPEC
```
You can see above that I have a packet identified by (DATABASE_ID, CREATE_ACCOUNT_SPEC) even though I have a ACCOUNTS_ID that my packet should have belonged to instead.

This may seem like common sense with the given example, but this is sometimes more obscure and while it won't break your application a good structure is the foundation of a great system.
## Setup and bind the reception
There is two useful classes to bind data reception : the _Client_ class and the _ReceptionProc_ class. Using the _Client_ class to bind reception is usually the best practice as it won't impact other clients. Using the _ReceptionProc_ class on the other hand allows you to bind reception to every client, even those not belonging to you.
### For every client and every packet
You can, but I do not recommend it, bind an action to every packet for every client, even those not belonging to you (your extension/application). To do so use the [ReceptionProc.ALL_PACKETS_RECEPTION field](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Network/PacketProc.cs#L23) and use it like any event. It takes a (_Client_, _Packet_) delegate. Example :
```
//bind an external method to all packets reception
public static void ReceiveAnyPacketFromAnyone(Client client, Packet p){...}
ReceptionProc.ALL_PACKETS_RECEPTION += ReceiveAnyPacketFromAnyone;

//bind a lambda...
ReceptionProc.ALL_PACKETS_RECEPTION += (Client c, Packet p) => ...;
```
### For every client but filter by packet identifiers
You can, if you need to, bind an action for every client but still filter by packet identifiers, using `ReceptionProc.Put`.
This method takes either 2 or 3 arguments, indeed a specifier is optional if you want to bind an action to every packet with a given ID regardless of the specifier. Consider the following example :
```
//bind an action to every client for a packet matching the given id and specifier
ReceptionProc.Put(TEST_ID, TEST_SPECIFIER,
    (Client client, Packet packet) => ...);

//bind an action to every client for a packet matching the given id regardless of the specifier
ReceptionProc.Put(TEST_ID,
    (Client client, Packet packet) => ...);
```
### For a single client and all packets
Now we're diving into better methods to handle data reception. This method allows you to bind data for a single client but for all the packets he's going to receive (even those handled by the framework). This is done using the _OnDataReception_ event which takes a (_Client_, _Packet_) delegate, like so :
```
//using an external method
private static void ReceivePacket(Client c, Packet p){...}
myClient.OnDataReception += ReceivePacket;

//using a lambda
myClient.OnDataReception += (Client c, Packet p) => ...;
```
### For a single client and filtering by packet identifiers
This is the best method to bind data reception. You will bind to a single client (one which belongs to your extension/application) and filter by packet identifiers. Albeit above methods have their uses, this one is the most recommended to guarantee a robust structure. This is done like so, using the _OnReception_ method which uses, like _OnDataReception_, a (_Client_, _Packet_) delegate as action to call :

```
//using an external method
private static void ReceivePacket(Client c, Packet p){...}
myClient.OnReception(myId, mySpecifier, ReceivePacket);

//using a lambda
myClient.OnReception(myId, mySpecifier,
    (Client c, Packet p) => ...);
```
Very much the same way as with _ReceptionProc_ (see above), you can omit to specify a specifier to bind an action to all packets with a given id.
## Best practice about binding data reception
### Server-side
We've reviewed all the methods to bind data reception. They all have their uses of course, but there is one best practice you should try to follow as much as possible. This is binding for single clients and filtering by identifiers. You usually do that for every one of your client in your extension, like that :
```
private static void ReceiveClient(Client c)
{
    c.OnReception(myId1, mySpecifier1, DO_SOMETHING);
    c.OnReception(myId2, mySpecifier2, DO_SOMETHING_ELSE);
}
```
See [the wiki page on extensions](https://github.com/Reymmer/honjo-net/wiki/Creating-your-own-server-extension) to get what I'm talking about. Using the method as I said above will allow you to have separate methods for different packets and actions while doing it for your clients only.
### Server-side addendum : check your types
Your should never trust your client to be sending valid and proper data. Indeed, even if 99.9% of your clients are legitimate users, the remaining 0.01% can single-handedly tarnish the whole experience of the others if no checks are implemented. This is true for any network application ; **never trust your clients**.

Thus, I highly recommend you to check the types of your packet contents first and foremost, and even then to consider that even with the right types some data might have been intently altered. See [this section on checking your packet content types](https://github.com/Reymmer/honjo-net/wiki/Packets#checking-the-contents-of-a-packet) and search on Google how to build your application to avoid malicious behaviour from the client.
### Client-side
Client-side you only have one client so of course any method is alright.