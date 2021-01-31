Serialization defines the way packets and data as a broad concept is decomposed into bytes to be sent over network. Depending on the type and method of serialization used, the final size of the bytes sent can greatly differ ; the speed of serialization, that is the speed of the decomposition can also vary a lot.

Needless to say, the serialization can mean the difference between a slow and unresponsive network application and a fast and reactive one.

The framework already implements three different types (for now) of serialization each with their advantages and drawbacks.
## BCL native serialization
Referenced just as NATIVE in the framework, this is the most basic type of serialization and is natively available in .net. 
It has several advantages, namely its ease of use and its flexibility. Furthermore, the framework uses it as a fallback when another method fails, because the object is too complex and/or too intricate. 

Indeed, this method stores a lot of information (a lot) and it does so using string identifiers for object fields, among other things. This has the advantage of making it very good at serializing anything (even very complex objects such as dictionaries of dictionaries and such...) but the size of the payload (the serialized byte array) is often large and the method is slow to process information.

Thus this method is best used as a fallback or auxiliary method in conjunction with faster, but less flexible methods.
## Protocol buffer (protobuf-net)
Protobuf-net is the .net implementation of Google's protocol buffer serialization by Marc Gravell. This is a robust and powerful serialization method, using integer keys and storing as little side-information as possible. As a result, it is very fast and the size of the payload is minimal, especially on objects with redundant informations. 

However, it comes at a cost as it is quite rigid and needs careful registration of serializable objects using contracts. Whereas with the native method you just add a _Serializable_ attribute in front of your classes, with protobuf-net, you need to specify which fields to serialize using the Proto (albeit they can be implicit but this has the drawback of losing some performance). You also need with inheritance to specify inheritance IDs with _ProtoInclude_ attributes.

I recommend you to check the [_Packet_ class](https://github.com/Reymmer/honjo-net/blob/master/Framework.Desktop/Network/Packet.cs) which illustrates the structure and usage of protobuf-net quite well, and also to check the [protobuf-net official GitHub](https://github.com/mgravell/protobuf-net).
## MessagePack-C#
This is a serialization library made by neuecc. MessagePack C# is a very fast serialization library and very much like protobuf-net has a very minimal payload size. It is probably even faster than protobuf-net due its extensive usage of pointers and memory peak. It is also built to be compatible with Unity whereas protobuf-net needs a more extensive integration. However, I did not yet implement yet with Framework.Unity but it should soon be the case.

Very much like protobuf-net, you must specify which fields to serialize using contracts. You also need a very specific constructor for MessagePack to work at its best and it is still quite rigid. It is, however, more lenient on inheritance and does not necessarily need contract attributes since the framework uses it with a _Typeless_ formatter.

It seems that MessagePack C# is the best of both worlds but I did not test it as extensively as protobuf-net and I have trouble not using the more flexible but slower _Typeless_ formatter, which is quite annoying.

Again, see the [_Packet_ class](https://github.com/Reymmer/honjo-net/blob/master/Framework.Desktop/Network/Packet.cs) to illustrate this and check the [official MessagePack-C# GitHub page](https://github.com/neuecc/MessagePack-CSharp).

***

## Change the serialization you use
You can change the serialization for a specific packet or a specific client. You can also change it globally for every client but this is ill-advised as it would change it for every client no matter the application/server extension they're connecting with/to. 

If you wish to change the serialization for every client, then the better option is simply, in your method to receive new clients, to change it or to change it in your client application and signal it to the server.

To change the serialization you use, you will use the [_Serialization_ class](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Network/Serialization.cs#L70) which is a pseudo-enum, meaning you use it as an enum with static values but you can also add new values. It means that yes, you can add new serialization methods. See below.
### Changing the serialization for a specific packet
See [the page on transmission settings](https://github.com/Reymmer/honjo-net/wiki/Transmission-settings#for-a-specific-packet) to see how to change the settings used when sending a single packet.
### Changing the serialization for a specific client
There is, indeed, a _DefaultSerialization_ property in every client object. But to change it you should instead use the [SetSerialization method](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Network/Client.cs#L619) which takes as parameters the new serialization and whether to signal the serialization change to the other side. 

If you choose to **NOT** signal, then only your side will send packets with the new serialization. If you do signal it, then the other side will also change its serialization method to use the new one. This is a case-by-case choice.
### Changing the default serialization globally (not recommended)
Just change `Packet.DEFAULT_SERIALIZATION`. This is not recommended and you instead should use [something like that](https://github.com/Reymmer/honjo-net/wiki/Transmission-settings#changing-the-settings-globally-but-on-a-per-client-basis).
## Adding your own serialization method
Your can add your own serialization methods as full parts of the _Serialization_ pseudo-enum. See the {TODO section pseudo enums} for more informations on pseudo-enums as a whole. 

You will need to register it using `Serialization.Register` and you will need to pass a _SerializationMethod_ as parameter. _SerializationMethod_ is an abstract class that your own serialization method must extend. It contains 4 methods :

- bool SetupPacket_PreSerialization(ref object[] contents): Allows you to setup the contents of a packet before it is serialized. It is mostly used if you need to wrap data and such (this is the case with protobuf-net, see [the ContentWrapper class](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Network/Packet.cs#L523)). It returns whether everything was alright (true) or if you had to use another serialization method as fallback because the contents were too complex (false).

- void SetupPacket_PostDeserialization(ref object[] contents): Allows you to setup the contents of a packet after it has been deserialized. If, for example, you have had to wrap your contents, you can unwrap them there.

- MemoryStream Serialize(Packet packet): Serializes a packet and returns the serialized data as bytes to be read from a MemoryStream. Remember to rewind the stream once you write in it otherwise the framework won't know what to read.

- Packet Deseriaize(Stream from): Deserializes a packet from a stream. Do note, however, that the stream is not necessarily a MemoryStream.

Once you have your _SerializationMethod_ setup, you merely need to register your method like that:

`Serialization s = Serialization.Register(myMethod);`

and then you can use it for your clients and packets. **Note that both sides of the exchange must have registered the serialization** and that if, for instance, you have multiple new methods added, they also must be registered in the same order on both sides.