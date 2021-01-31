Headers are the main way to identify the nature of packets. Indeed, negative headers specify that the packet is sent to inform on an error on previous data, and positive headers are used as mere information.
## Default headers
The packet class contains default headers which will be probably enough for a lot of uses. Follows a complete, updated and exhaustive list of default headers.
### The OK header
The OK header is equal to 0 and signals nothing in particular. Your client-side will probably almost always use it ; your server-side however should also use some other headers.
### Default negative headers
Negative headers signal an error on previous data. Here is a list of all default negative headers :

- PACKET_MALFORMED : This header specifies that data previously sent was malformed, had unexpected or invalid content, or lacked data.

- AUTH_DENIED : The client tried to access data or perform an action that he was not allowed to.

- NO_REQUEST_MATCH : The client requested data using parameters but no result were found. This is often used when the server acts as an intermediary between a database and a client.

- AMBIGUITY : A previous request presented an ambiguity that could not be resolved.

- UQC_BROKEN : The client tried to set data violating a constraint of unicity. Especially used with databases.

- ERROR : An generic and unspecified error.

- UNKNOWN_HEADER : Mainly used when trying to transliterate (ie get an header value from its name) a header.
### Default positive headers
Positive errors are used to signal information and/or success regarding a requested action. Here is a list :

- ACK : Very much used to signal the good processing of sensible data and to tell the client of the success of a previous action. For instance, the client dispatching its public PGP key to the server is an ACK because it is a response to previous data (the server dispatching its own public key).

- YES : Respond to a question asked by the other side affirmatively.

- NO : Respond to a question asked by the other side negatively.

- CONFIRMATION_AWAIT : This side is waiting for a confirmation from the other side concerning a previous request.

- CONFIRMATION : This side confirms a previous request.

- FORWARD : This packet was previously sent to another client but is being forwarded by the server.
## Creating your own header
You will probably at some point need to create your own headers. Since headers are merely objects of type _sbyte_ you can theoretically use anything as header. But since some values are natively used by the framework, it is good practice to follow certain rules when creating new headers.
### Use constants
This cannot be said enough and goes beyond properly using the framework as it is a good coding practice. Do not use magic header values when creating your packets, define them as constants.
### Make sure these headers are free
Since some values are already used by the framework, you should base your header constants on `Packet.FIRST_AVAILABLE_NEGATIVE_HEADER` and `Packet.FIRST_AVAILABLE_POSITIVE_HEADER`. For example :
```
public const sbyte SKY_IS_BLUE_HEADER = Packet.FIRST_AVAILABLE_POSITIVE_HEADER;
public const sbyte SKY_IS_NOT_BLUE_HEADER = Packet.FIRST_AVAILABLE_POSITIVE_HEADER + 1;
public const sbyte I_DID_NOT_UNDERSTAND_HEADER = Packet.FIRST_AVAILABLE_NEGATIVE_HEADER;
```
You can see here that the new headers we created are safe to use since we make sure we're not using values already used by the framework. In the case of multiple extensions and/or multiple applications on the same server where several use new headers, think about it and act accordingly.
## Addendum
In any case, it usually isn't tragic if you have wrong headers and/or mismatches, as can be the case with several applications. Indeed, headers do not have any implication in the logic of an application and are merely to signal something. This is not the case for IDs and Specifiers where a mismatch can cause logic errors.