Server extensions are class libraries made to be used by the honjo server. In order to do so, an extension must follow certain rules.
## It must use honjo-net.network as dependency
An extension must obviously use honjo-net.network in order to handle clients and packets.
## It must have a server interaction class (IMPORTANT)
An extension must ALWAYS have a server interaction class in order for the server to interact with the extension.

A server interaction class is a public class located in the **Honjo.Interaction** namespace (IMPORTANT) named either

- **ServerInteraction**

- **ServerInteraction2**

- **ServerInteraction3**

It is possible to have multiple ServerInteraction classes, the server will use them all. For now, you can only add numbers after the name up to 3, I can add more if you contact me. This strategy is used if you have, say, extensions referencing each other.

Here is an example of a server interaction class :

```
namespace Honjo.Interaction
{
    public class ServerInteraction
    {
    }
}
```
### The server interaction class must contain a load method
Once you have a ServerInteraction class, it is possible to leave it at that but you won't be able to do much with it. It is then recommended to have one (or more if you have several classes) load method.

A load method is a **static method named _EXTERN_ServerLoad** which takes a _Logging_ as sole parameter and returns a _Dictionary<PEndPoint, Action<Client>>_. Thus the full declaration of the method is as follows :

`public static Dictionary<PEndPoint, Action<Client>> _EXTERN_ServerLoad(Logging serverLogger)`

Indeed, the _Logging_ passed as argument is the server logger, which you can use to log informations directly to the server. This includes both logging information to the console and to the log file of the server. For more informations on that, see {TODO logging}.

The method returns a _Dictionary<PEndPoint, Action<Client>>_. 

The key is a PEndPoint, which is basically just a wrapper object composed of a port and a protocol. Thus you can just do `new PEndPoint(yourPort, yourProtocol)`. [More informations on protocols](https://github.com/Reymmer/honjo-net/blob/bcdf4d21627cf8f2e8925d83b8962fc086e460b5/Framework.Desktop/Network/Protocol.cs#L10) ; as of now, only TCP is available albeit UDP was planned but presented structure issues. Please do not use it, even though it has been kept for future expansion. 

The value of the dictionary is a delegate, an Action<Client> which takes methods returning nothing (void) and taking a _Client_ as sole parameter. Since you will be referencing it from a static context, this method will probably have to be static too. Example of the definition of such method :

`public static void example(Client client)`

This method will be called when a client is connected on the PEndPoint (on a port with a given protocol) given as key to the dictionary. I'll illustrate :

```
public static Dictionary<PEndPoint, Action<Client>> _EXTERN_ServerLoad(Logging serverLogger)
{
    return new Dictionary<PEndPoint, Action<Client>>()
    {
        {new PEndPoint(5100, Protocol.TCP), Receive1},
        {new PEndPoint(5101, Protocol.TCP), Receive2}
    };
}

private static void Receive1(Client client){...}
private static void Receive2(Client client){...}
```

We can see here that when a client connects on the port 5100 using TCP as protocol, the method Receive1 will be called with said client. When another client connects on the port 5101 using TCP, the method Receive2 will be called.

This in fact allows you to reserve ports for your extensions and to bind different methods to different ports and to provide a flexible handling of clients. Most of the time though, you will have a single method and reserve multiple ports bound to this single method. **Do note, however that a port can only be bound once per server, so if you have several extensions act accordingly**.
### The server interaction class can contain an unload method
The server interaction class, very much like the load method, can contain a **static method named _EXTERN_ServerUnload** which returns nothing (void) and takes no argument. The method is called when the server shuts down or unloads the extension. Contrary to a load method which is crucial in order to handle clients, an unload method is perfectly optional. Full definition of an unload method for the sake of example :

`public static void _EXTERN_ServerUnload(){...}`
### Example of a complete definition of a server interaction class
```
namespace Honjo.Interaction
{
    public sealed class ServerInteraction
    {
        //for the example
        private static Disposable myDisposableObject;
        public static Logging serverLogger;

        public static Dictionary<PEndPoint, Action<Client>> _EXTERN_ServerLoad(Logging serverLogger)
        {
            ServerInteraction.serverLogger = serverLogger;
            return new Dictionary<PEndPoint, Action<Client>>()
            {
                {new PEndPoint(5100, Protocol.TCP), ReceiveClient},
                {new PEndPoint(5101, Protocol.TCP), ReceiveClient}
            };
        }
        public static void _EXTERN_ServerUnload() => myDisposableObject.Dispose();

        private static void ReceiveClient(Client client)
        {
            //in this example, let's bind the reception of a packet
            client.OnReception(ID, SPECIFIER, METHOD);
        }
    }
}
```

In the above example, we chose to bind the reception of a certain type of packet (known by its couple of id and specifier) to a certain method. For more information on that see [the wiki page on handling data reception](https://github.com/Reymmer/honjo-net/wiki/Handling-data-reception).
## It must be named properly
Your extension assembly, which must be a dll (as is the case with class libraries), must have a proper name and thus be named Extension.(your app name).dll in order for the server to recognise it as an extension file. Example :

`Extension.Test.dll`
## It must be placed in a proper folder
Your extension, in order for the server to load it, must be placed somewhere proper. This can be :

- Either right next to the HonjoServer.exe but it is not recommended especially if you have several extensions because it can get your server folder very messy

- Or preferably in a folder named extensions. This folder is located next to the HonjoServer executable.
## Conclusion
Once every above step has been properly followed, you can then launch HonjoServer.exe and your extension should be loaded and ready for use. It is up to you then to implement your own application logic, bind packet reception and such.
## Addendum : debug
You should be able to debug your extension just by setting debug mode in Visual Studio to "launch external executable" and set said executable to the HonjoServer executable. If you wish to have full debug information and stack trace, I cannot recommend enough to retrieve the [HonjoServer.pdb](https://github.com/Reymmer/honjo-net/blob/master/Server/out/HonjoServer.pdb) in the [out folder on GitHub](https://github.com/Reymmer/honjo-net/tree/master/Server/out)