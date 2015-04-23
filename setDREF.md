Sets the specified dataref to the specified value.

#### Syntax
Language | Signature
---------|-----------
C        |`int setDREF(XPCSocket sock, const char* dref, float value[], int size)`
MATLAB   |`setDREF( dref, value, socket )`
Java     |`void setDREF(String dref, float[] value)`
Python   |`setDREF(dref, value)`

##### Parameters
`sock` (C): The socket used to send the command.

`dref`: The name of the dataref to set.

`value`: An array of values representing the data to set.

`size` (C): The number of items in `value`.

##### Return value
C: A negative value if an error occurs, otherwise 0.

#### Remarks
Dataref names and their associated data types can be found on the
[XPSDK wiki](http://www.xsquawkbox.net/xpsdk/docs/DataRefs.html). The size of
`value` should match the size given on that page. XPC currently sends all values
as floats regardless of the type described on the wiki. This doesn't cause any
data loss for most datarefs.

#### Exceptions
C Error Code|Java Exception|Python Error|Description 
------------|--------------|------------|-----------
-1|Error||The length of dref is greater than 255 characters
-2|Error||There are more than 255 items in `value`
-3|IOException||The client is unable to send the command

#### Examples
##### C
```c
#include "xplaneConnect.h"

XPCSocket sock = aopenUDP("127.0.0.1", 49007);

// Set the status of the gear handle
char* dref = "sim/cockpit/switches/gear_handle_status";
float value = 0.0F;
setDREF(sock, dref, &value, 1);

closeUDP(sock);
```

#### MATLAB
```matlab
import XPlaneConnect.*

dref = {'sim/cockpit/switches/gear_handle_status'};
value = [0.0];

setDREF(dref, value);
```

##### Java
```java
import gov.nasa.xpc.XPlaneConnect;

try(XPlaneConnect xpc = new XPlaneConnect())
{
    String dref = "sim/cockpit/switches/gear_handle_status";
    float[] value = [0.0F];
    xpc.setDREF(dref, value)
}
```