Opens a new UDP socket, binding the incoming port and storing the outgoing host and port. For object oriented clients, calling the constructor is equivalent to calling `openUDP`.

#### Syntax
Language | Signature
---------|-----------
C|`struct xpcSocket openUDP(unsigned short port_number, const char *xpIP, unsigned short xpPort)`
MATLAB|`function [socket] = openUDP(port, varargin)`
Java|`XPlaneConnect(int port, String xplaneHost, int xplanePort, int timeout)`
Python|N/A

##### Parameters
`port`/`port_number`: The port on which the client wants to receive data.

`xpIP`/`xplaneHost` (C, Java): The hostname of the X-Plane server.

`xpPort`/`xplanePort` (C, Java): The port on which the XPC plugin is listening.

`timeout` (Java): The period (in milliseconds) after which read attempts will fail.

##### Return value
C & MATLAB: A structure describing an opened socket.

Java & Python: An initialized instance of the client.

#### Exceptions
Error Code|Exception|Description 
----------|---------|-----------
-|SocketException|The incoming port could not be bound
-|UnknownHostException|The specified X-Plane host could not be resolved

#### Example
##### C
```c
#include "xplaneConnect.h"
readfd = openUDP(49055, IP, PORT); //Open socket for receiving
sendfd = openUDP(49077, IP, PORT); //Open socket for sending
// Use sockets
closeUDP(readfd);
closeUDP(sendfd);
```

##### MATLAB
```matlab
import XPlaneConnect.*;
Socket = openUDP(49005);
% Use socket
closeUDP(Socket);
```

##### Java
````java
import gov.nasa.xpc.XPlaneConnect;
try(XPlaneConnect xpc = new XPlaneConnect())
{
    // Use socket
}
````