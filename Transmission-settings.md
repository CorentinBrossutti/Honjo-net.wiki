Transmission settings define the way data is transmitted. That includes serialization, encryption and compression. They can be changed on a specific packet when sending it or on a per-client basis. The default serialization can also be changed globally for every client but this is not advised since it will change it for every client even those not belonging to your application. 

Transmission settings all use pseudo-enums for their definition, meaning you use them with unique identifiers and static fields but you can dynamically add values to it.
## Summary of the different settings
### Serialization
Serialization defines the way packets and data is encoded as bytes to be transmitted. See the [page on serialization](https://github.com/Reymmer/honjo-net/wiki/Serialization) for more detailed information.
### Encryption
Encryption defines the way data is encrypted to be safely sent and how sensible data is encapsulated. See {TODO security} for more information on how the framework handles security and {TODO encryption} to review the way encryption is managed.
### Compression
Compression defines the way data is compressed and reduced in size when sending or storing it. See {TODO compression} for more detailed information on compression.
## Retrieve the transmissions settings
You can retrieve the transmission settings for a client using the properties starting with Default, such as _DefaultSerialization_.

You cannot retrieve the transmission settings for a single packet as this wouldn't be of much use anyway.

You can retrieve the default serialization used by accessing `Packet.DEFAULT_SERIALIZATION`.

The default compression is `Compression.NONE` (no compression) and the default encryption is RSA 2048 for asymmetric and AES 256 for symmetric encryption.
## Change the transmission settings
### For a specific packet
This is pretty straightforward. You have the _Send_ method for every _Client_ object and you can pass several argument to it in order to change the transmission settings. Consider this example :

`client.Send(p)`

The packet p will be sent using the default settings of **this client**. But say you call the method like that :

`client.Send(p, EncryptionBase.NONE, Serialization.NATIVE, Compression.GZIP)`

Then you have effectively changed the transmission settings for this packet and set the packet to not be encrypted, to be using the BCL native serialization and to use the GZIP compression. No need to do anything on the other side, it will automatically recognise it as-is. You can even do :

`client.Send(p, myEncryption, mySerialization, myCompression)`

with _myEncryption_, _mySerialization_ and _myCompression_ being valid registered values and if you properly registered them on the other side it will work too!

I advise you to check the [_Send_ method in the code](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Network/Client.cs#L758) to see more clearly what's happening.
### For a specific client
You can change the default transmission settings for a client, meaning that when you will use the default _Send_ method with no parameters, it will use the new ones you set.

This is very simple, just use the Default<XXX> properties on your client object like this :

`myClient.DefaultCompression = Compression.DEFLATE_RAW`

or, say, in the case you created your own compression method

`myClient.DefaultCompression = myCompression`

So nothing too complex here. There is only one exception however. You should use the _SetSerialization_ to change the serialization method. See [the detailed section on the Serialization page](https://github.com/Reymmer/honjo-net/wiki/Serialization#changing-the-serialization-for-a-specific-client) for more information.

For now, except for the serialization where you just have to set signal to true when using the _SetSerialization_ method, you have to change it on both sides. There will probably be such a method for encryption and serialization too in the future.
### Changing the settings globally
You can only change the serialization globally by changing the `Packet.DEFAULT_SERIALIZATION` static field. This will change the default serialization for every new client, even those not related to your extension/application. This is not really advised but this is doable.
### Changing the settings globally, but on a per-client basis
What I mean is that, if you want to change the default settings for every client, it's a much better practice to just change it for every client connecting to your extension/application as well as on your client-side application. Example, in your method where you receive new clients (see [the page on server extensions](https://github.com/Reymmer/honjo-net/wiki/Creating-your-own-server-extension#the-server-interaction-class-must-contain-a-load-method) for more information) :
```
public static void ReceiveClient(Client client)
{
    client.DefaultCompression = ...;
    client.DefaultSymEncryption = ...;
    client.SetSerialization(...);
}
```
Thus you will change the default settings globally (as in for every client) but for your clients only.