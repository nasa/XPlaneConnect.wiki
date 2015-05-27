Sets the camera view in X-Plane.

Note: This command currently works on Windows only.

#### Syntax
Language | Signature
---------|-----------
C        |`int sendVIEW(XPCSocket sock, VIEW_TYPE view)`
MATLAB   |`sendVIEW(view, socket )`
Java     |`void sendVIEW(ViewType view)`
Python   |`sendVIEW(view)`

##### Parameters
`sock` (C): The socket used to send the command.

`view`: The desired camera view. The available views are given by the
`VIEW_TYPE` enum in C, the `ViewType` enum in Java and MATLAB, and by
constants defined in the `ViewType` class in Python.

`socket` (MATLAB): An optional reference to a socket opened with `openUDP`
that should be used to send the command.

##### Return value
C: A negative value if an error occurs, otherwise 0.

#### Exceptions
C Error Code|Java Exception|Python Error|Description 
------------|--------------|------------|-----------
-1|--||An invalid view was specified

#### Examples
##### C
```c
#include "xplaneConnect.h"
XPCSocket sock = openUDP(49077, IP, PORT);

// Set the camera to Chase
sendVIEW(sock, XPC_VIEW_CHASE);

closeUDP(sock);
```

##### MATLAB
```matlab
import XPlaneConnect.*;

% Set the camera to Chase
sendVIEW(ViewType.Chase)
```

##### Java
```java
import gov.nasa.xpc.XPlaneConnect;

try(XPlaneConnect xpc = new XPlaneConnect())
{
    // Set the camera to Chase
    xpc.sendVIEW(ViewType.Chase);
}
```

##### Python
```python
from xpc import XPlaneConnect

with XPlaneConnect() as client:
    # Set the camera to Chase
    client.sendVIEW(ViewType.Chase)
```