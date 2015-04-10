#Plugin Information
##Components
The following components make up the X-Plane Connect plugin. All components are written in C++. In general, there is a one-to-one correspondence between the components described below and a header file bearing the same name.

###[[Log]]
The Log component facilitates the logging of information about what the XPC plugin is doing while it is running. Logging is accomplished through two methods. Other components can write to the XPC log either by calling `Log::WriteLine` to write a string to the log directly, or `Log::FormatLine` to write a formatted string to the log.

###[[Drawing]]
The Drawing component provides functionality for rendering graphics in the X-Plane environment. Currently, this includes writing a single text string on the screen, and rendering a sequence of waypoints in the X-Plane world.

#Network Information

#Client Information