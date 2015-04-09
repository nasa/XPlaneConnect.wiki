Adds, removes, or clears waypoints. Waypoints are three dimensional points on or above the Earth's surface that are represented visually in the simulator. Each point consists of a latitude and longitude expressed in fractional degrees and an altitude expressed as meters above sea level.

#### Syntax
Language | Signature
---------|-----------
C|`short sendWYPT(struct xpcSocket sendfd, WYPT_OP op, float points[], int numPoints)`
MATLAB|`function status = sendWYPT(op, points)`
Java|`public void sendWYPT(WaypointOperation op, float[] points)`
Python|`sendWYPT(op, points)`

##### Parameters
sendfd(C): The socket used to send the command.

op: The operation to perform. In C, valid operations are contained in the `WYPT_OP` enum. In Java, valid operations are contained in the `WaypointOperation` enum. In MATLAB and Python, numeric values are used. Pass `1` to add waypoints, `2` to remove waypoints, and `3` to clear all waypoints.

points: An array of floating point values representing latitude, longitude, and altitude triples. The length of this array should always be divisible by 3.

numPoints (C): The number of points passed. For other languages, this value is automatically determined by dividing the length of `points` by 3.

IP (MATLAB): The hostname of the X-Plane server

port (MATLAB): The port on which the X-Plane server is listening

#### Remarks

Waypoints are always sorted in the order they were added. To move a waypoint to an arbitrary point int the sequence requires deleting the waypoint, deleting all waypoints after the desired point in the sequence, and finally re-adding all deleted waypoints in the desired order.

#### Exceptions
Error Code|Exception|Description 
----------|---------|-----------
1|IOException|The client is unable to send the command

#### Examples
##### C
```c
#include "xplaneConnect.h"
sendfd = openUDP(49077, IP, PORT);
//Set a single waypoint over South San Francisco bay
float points[] = { 37.524, -122.06899, 2500 };
sendWYPT(sendfd, xpc_WYPT_Add, points, 1);
closeUDP(sendfd);
```

##### MATLAB
```matlab
import XPlaneConnect.*;
%Set a single waypoint over South San Francisco bay
points = [ 37.524, -122.06899, 2500 ];
status = sendWYPT(1, points);
```

##### Java
````java
import gov.nasa.xpc.XPlaneConnect;
try(XPlaneConnect xpc = new XPlaneConnect())
{
    //Set a single waypoint over South San Francisco bay
    float points[] = { 37.524, -122.06899, 2500 };
    xpc.sendWYPT(sendfd, WaypointOperation.Add, points);
}
````