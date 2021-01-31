I always built honjo-net with security and privacy in mind. This is why there is an extensive usage of encryption and that by default every exchange is fully encrypted.
## Encryption
The framework uses encryption via the Crypt library which itself depends on BouncyCastle which is a robust encryption library. There is two differentiated methods of encryption: asymmetric and symmetric. I won't extend too much on this since you should see {TODO encryption} for that.
## Administration and admin rights
The HonjoServer foundation already includes a lot of administrative operations like shutting down the server, retrieving the properties of a given client, retrieving the journal of the server, checking the logs, etc. Those extensive administration operations are there because there was (and still is, albeit it is not published as I'm writing those lines) a GUI-based administration panel where you could perform them.

I advise you to check [the PacketOperations.cs file](https://github.com/Reymmer/honjo-net/blob/master/Framework.Desktop/Server/PacketOperations.cs) which contains the definition for all those administrative operations.

In order to perform almost all of those operations, a client must be authenticated as admin, that is he must have full rights. You can check the admin status of a client using the _IsAdmin_ property. In order for a client to gain full rights, he must send a packet with the following structure :
```
Header: Doesn't matter
ID: AUTH_ID (1)
Specifier: AUTH_ADMIN_SIG_SPEC (3)
Contents:
- CryptString: The encapsulated administration password (see below for encapsulation/decapsulation).
```
If the password sent is the good one, then the server responds with an ACK and the client is considered an admin. If not, then the server disconnects the client and flags it (logs the client) as suspicious.
### The confirmation password
There is, as we said, a password to grant full rights to a client. There is also, however, another password called the confirmation password for very sensitive operations such as shutting down the server.
### Setting the administration/confirmation password
The default administration and confirmation passwords can be found [here, in the ServerData.cs file](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Server/ServerData.cs#L19). You can see that if you do not define them, then everybody who knows about the framework can grant himself admin rights which is extremely dangerous.

So, to set up a new password you need two files ; from the root where the HonjoServer.exe is located :
```
pwd/admin.hash -- Contains the administration password
pwd/confirmation.hash -- Contains the confirmation password
```
You must put in each of these files the bcrypt-hashed password that you want. You can use websites such as https://www.bcrypt.fr to get that. Remember, the files must contain nothing but the hashes, not even a line break.
## _CryptObj_, _CryptString_, encapsulation and decapsulation
Sensitive data such as passwords is usually not sent as-is even on fully encrypted transmissions using AES. You will usually encapsulate your sensitive data to encrypt them asymmetrically to ensure full privacy of highly sensitive data.
### _CryptObj_
A _CryptObj_ is an encapsulated and encrypted generic object. Since encrypted data has to be bytes, this requires you to pass an encoding/serialization function (`Func<T, byte[]>`) as parameter of the constructor to translate the object into an array of bytes. See [the constructor of _CryptObj_ and the related doc](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Crypt/CryptObj.cs#L56) for more information on how to construct your _CryptObj_. A _CryptObj_ is usually used if you need to encapsulate data that is not a string-literal or that cannot be translated to a string.
### _CryptString_
A _CryptString_ is an encapsulated and encrypted string literal. With a _CryptString_ you can supply, instead of a generic function the encoding to use to transliterate the string into an array of bytes. If you omit it, UTF-8 is used by default. A _CryptString_ is much more convenient to use than a _CryptObj_ and you will find few cases where you are forced to use a raw _CryptObj_. See [the _CryptString_ class](https://github.com/Reymmer/honjo-net/blob/a11eb88e15e47d9982c14172d510a5f28914e44f/Framework.Desktop/Crypt/CryptObj.cs#L85) for more informations.
### Client encapsulation
You can, for more convenience, use the exchange parameters of a client to encapsulate your data. See for yourself :

`CryptString cs = myClient.Encapsulate("test", asym: true);`

or

`CryptObj<TestObj> cs = myClient.Encapsulate(myEncodingFunc, myTestObj)` for generic CryptObj

This will use, in this case, the asymmetric public key of the other-side to encrypt the data. Thus you will need to send it to the other side which will decrypt it with its own private key. You can also set asym to false if you wish to use the symmetric parameters of the exchange to encrypt the data but I do not recommend it as this is pretty useless anyway. The asym parameter is optional.

This method of encapsulating data is very useful to add an extra layer of security to send small chunks of sensitive data (remember: you can asymmetrically encrypt/encapsulate more than 255 bytes of data) without having to bother about creating new PGP key pairs and such.
### Client decapsulation
The same way as above but opposite, you can decapsulate data as such :

`string s = myClient.Decapsulate(myCryptString, true);`

or

`TestObj myTestObj = myClient.Decapsulate(myCryptObj, myDecodingFunc);` to decapsulate generic CryptObj

Again, the asym argument is optional. It will use the encryption parameters of the exchange to decapsulate the data.
### Example of encapsulation/decapsulation
Say you want to send an encrypted string password. This is quite easy :
```
CryptString pwd = myClient.Encapsulate(myPassword);
Packet p = new Packet(Packet.OK_HEADER, myId, mySpecifier, pwd);
myClient.Send(p);
```
And then even if someone intercepts the packet as clear data and manages to reconstruct it (unlikely if the exchange is fully encrypted), he cannot access the password in clear. For that he would need the private key of the other side which is extremely hard to get.

And then on the receiving side :
```
public static void ReceivePasswordPacket(Client c, Packet p)
{
    if(!p.OfType(out CryptString cs))
        return;
    string password = c.Decapsulate(cs);
}
```
I used what I call packet content interpolation. See [the section on packet content interpolation](https://github.com/Reymmer/honjo-net/wiki/Packets#the-best-of-the-best-packet-content-interpolation) for more information. This method allows you to easily and clearly make sure your packet content is of the right type. Below is a more conventional example :
```
public static void ReceivePasswordPacket(Client c, Packet p)
{
    if(!(p[0] is CryptString))
        return;
    string password = c.Decapsulate(p[0]);
}
```
## On a final note : do not trust your clients
I can not say it enough. Even in the case where you checked the types of your packet contents and everything seems fine (see [this section on packet content types](https://github.com/Reymmer/honjo-net/wiki/Packets#checking-the-contents-of-a-packet)), consider evaluating the coherence of your data to avoid allowing the 0.01% of non-legitimate users to screw up the experience of the remaining 99.9%.

The framework allows you to forget about a lot of annoying stuff and allows you to easily ensure your packets are valid but even then this does not mean said packets are legitimate. Bear that in mind.