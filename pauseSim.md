Pauses or un-pauses the physics simulation engine in X-Plane.

#### Syntax
Language | Signature
---------|-----------
C|`short pauseSim(struct xpcSocket recfd, short pause)`
MATLAB|`function status = pauseSim( pause, varargin )`
Java|`public void pauseSim(boolean pause)`
Python|`pauseSim(pause)`

##### Parameters
xpcSocket (C): The socket used to send the command.

pause: `true` (or `1`) to pause the simulation; `false` (or `0`) to resume.

IP (MATLAB): The hostname of the X-Plane server

port (MATLAB): The port on which the X-Plane server is listening

#### Exceptions
Error Code|Exception|Description 
----------|---------|-----------
1|IOException|The client is unable to send the command

#### Examples
##### C
```c
#include "xplaneConnect.h"
sendfd = openUDP(49077, IP, PORT);
pauseSim(sendfd, 1); // Pause simulation
pauseSim(sendfd, 0); // Un-pause simulation
closeUDP(sendfd);
```

##### MATLAB
```matlab
import XPlaneConnect.*;
status = pauseSim(1); // Pause simulation
status = pauseSim(0); // Un-pause simulation
```

##### Java
````java
import gov.nasa.xpc.XPlaneConnect;
try(XPlaneConnect xpc = new XPlaneConnect())
{
    xpc.pauseSim(true); // Pause simulation
    xpc.pauseSim(false); // Un-pause simulation
}
````