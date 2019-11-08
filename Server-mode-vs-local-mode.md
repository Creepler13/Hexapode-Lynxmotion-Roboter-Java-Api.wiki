An instance of `Hexapode` can run in two different modes: _client mode_ and _local mode_. Local mode means that all instructions are executed on the device running the programme itself and client mode means that the instance must be connected to a `DevServer` to send commands to be executed by another device.

This page covers the differences between the two.
## Which mode does my programme run in?
If you used `Hexapode.getClient()` the first time you requested an instance of `Hexapode`, your programme is running in client mode because it forces the returned instance to be in that mode. If you already created an instance using `Hexapode.getInstance()` and got a client instance, `Hexapode.getClient()` will throw an `IllegalStateException` informing you about that circumstance.

However, if you used `Hexapode.getInstance()` the first time you requested an instance of `Hexapode`, it depends on whether Pi4J could be found and loaded. If Pi4J can not be found, `getInstance` automatically assumes your device not to be a Hexapod, enters client mode and prints the following to the console:
```
Pi4J was not found! This is normal if you are not using this API on a hexapod.
On a hexapod, make sure that you have added Pi4J to the classpath.
This host can only be used as a client!
```
Otherwise, your instance of `Hexapode` is running locally (in local mode).
### Getting the mode programmatically
Simply call `isClient()` on an instance of `Hexapode` to get a boolean which is true if the instance is running in client mode.
## Differences
The most important thing to remember when using _client mode_ is to call `connectToDevServer` right after requesting the instance for the first time. Before calling `connectToDevServer` in client mode, every command will fail with an `IllegalStateException`.

Although the methods in `Hexapode` behave largely the same in both modes, there are some differences to take into account. These are listed in the table below:

| Method                                                                                     | Local mode                                | Client mode                                                       |
|--------------------------------------------------------------------------------------------|-------------------------------------------|-------------------------------------------------------------------|
| `getClient()`                                                                              | Fails throwing an `IllegalStateException` | Returns the shared instance of the Singleton (like getInstance()) |
|  `connectToDevServer(String hostname)` and `connectToDevServer(String hostname, int port)` | Fails throwing an `IllegalStateException` | Connects to the DevServer (see JavaDoc)                           |
| `isClient()`                                                                               | Returns `false`                           | Returns `true`                                                    |

All other methods should behave the same if used properly (see documentation).