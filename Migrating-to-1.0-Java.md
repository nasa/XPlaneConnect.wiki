The Java client is nearly unchaged from the version in which it was introduced.

1. The order of parameters for constructors that specify network information has changed to match other clients.
 * Fix: Move the `port` argument from first to third position
 * Ex: `XPlaneConnect(49007, "127.0.0.1", 49009)` becomes `XPlaneConnect("127.0.0.1", 49009, 49007)`
2. No other breaking changes have been made to the Java client.