Closes an open socket, freeing all ports associated with the socket.

#### Syntax
Language | Signature
---------|-----------
C|`closeUDP(struct xpcSocket socketNumber)`
MATLAB|`function [socket] = closeUDP(socket)`
Java|`public void close()`
Python|N/A

##### Parameters
`socketNumber`/`socket` (C, MATLAB): The socket to close.

#### Remarks
It is not strictly necessary to call `close` for Java clients, however not doing so will result in the inbound and outbound sockets used by the client remaining bound until the client object is garbage collected. Whenever possible, the Java client should follow the ["try with resources"](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html) pattern.

#### Exceptions
Error Code|Exception|Description 
----------|---------|-----------
None||

#### Example
See [[openUDP]].