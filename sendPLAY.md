Sends a message controlling a playback file.

#### Syntax
Language | Signature
---------|-----------
C        |`int sendPLAY(XPCSocket sock, PLAY_OP op, char* path)`
MATLAB   |`sendPLAY(op, path, socket)`
Java     |`void sendPLAY(PlaybackOp op, String path)`
Python   |`sendPLAY(self, op, path = None)`

##### Parameters
`sock` (C): The socket used to send the command.

`op`: The operation to perform:
 - 1: Start recording
 - 2: Stop recording (ignores `path`)
 - 3: Start playback
 - 4: Stop playback (ignores `path`)

`len` (C): The length of `path`

`path`: The location to store a file (if starting recording) or to read a
file (if starting playback). `path` is relative to the X-Plane installation
directory.

`socket` (MATLAB): An optional reference to a socket opened with `openUDP` that
should be used to send the command.

##### Return value
C: A negative value if an error occurs, otherwise 0.

#### Remarks

Points are recorded and played back frame by frame. This should result in
smooth playback for files generated on the same machine. If files are
recorded on one machine and played back on another machine with significantly
different hardware, time stretching may occur.

Recording and playback are fully independent actions. Even though I can't see
any reason it would be useful, you can record and playback from different
files simultaneously.

#### Exceptions
C Error Code|Java Exception          |Python Error|Description 
------------|------------------------|------------|-----------
-1          |-                       |ValueError  |An invalid value is specified for `op`
-2          |IllegalArgumentException|ValueError  |`path` is greater than 255 characters
-3          |IOException             |OSError     |The client is unable to send the command

#### Examples
##### C
```c
#include "xplaneConnect.h"
XPCSocket sock = aopenUDP();

// Start Recording
sendPLAY(sock, 1, "PlaybackFile.xpc");

// Let the user fly around for a bit
Sleep(100000); // Note: Sleep is a Windows specific function, use sleep(10) on Linux

// Stop Recording and initiate playback
sendPLAY(sock, 2, NULL); // path is ignored on stop operations
sendPLAY(sock, 3, "PlaybackFile.xpc");

// Let the simulation play back some of the flight
Sleep(5000);

// Stop playback early.
sendPLAY(sock, 4, NULL);
// Playback will also end automatically if thge end of the playback file is reached

closeUDP(sock);
```

##### MATLAB
```matlab
import XPlaneConnect.*;

%% Start Recording
sendPLAY(1, 'PlaybackFile.xpc');

%% Let the user fly around for a bit
pause(10);

%% Stop Recording and initiate playback
sendPLAY(2, ''); % path is ignored on stop operations
sendPLAY(3, 'PlaybackFile.xpc');

%% Let the simulation play back some of the flight
pause(5);

%% Stop playback early.
sendPLAY(4, '');
% Playback will also end automatically if thge end of the playback file is reached
```

##### Java
```java
import gov.nasa.xpc.XPlaneConnect;

try(XPlaneConnect xpc = new XPlaneConnect())
{
    // Start Recording
    xpc.sendPLAY(1, "PlaybackFile.xpc");

    // Let the user fly around for a bit
    Thread.Sleep(100000);

    // Stop Recording and initiate playback
    xpc.sendPLAY(2, null); // path is ignored on stop operations
    xpc.sendPLAY(3, "PlaybackFile.xpc");

    // Let the simulation play back some of the flight
    Thread.Sleep(5000);

    // Stop playback early.
    xpc.sendPLAY(4, null);
    // Playback will also end automatically if thge end of the playback file is reached
}
```

#### Python
```python
import xpc

with xpc.XPlaneConnect() as client:
    // Start Recording
    client.sendPLAY(1, "PlaybackFile.xpc");

    // Let the user fly around for a bit
    sleep(10);

    // Stop Recording and initiate playback
    client.sendPLAY(2); // path is ignored on stop operations
    client.sendPLAY(3, "PlaybackFile.xpc");

    // Let the simulation play back some of the flight
    sleep(5);

    // Stop playback early.
    client.sendPLAY(4);
    // Playback will also end automatically if thge end of the playback file is reached
```