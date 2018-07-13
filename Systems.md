## Engine Systems

This section details systems implemented thus far for the engine.
The System_Interface details 3 virtual methods all systems inherit: 
* A safe (post-context creation) initialization function
* A main-loop update function (with delta-time argument)
* A secondary threaded update function (with delta-time argument)


### _**Why 2 update functions?**_
The main update function is called every frame for every system, so if anything that needs frequent updating can be offloaded to a second thread to avoid stalling the rendering/physics pipeline, then they can be implemented in the threaded version instead.
For example, visibility calculations are currently offloaded entirely to the second thread.

The engine currently requires the following base systems:
* System_Graphics
* System_Input
* System_Logic
* System_PerfCounter (temporary)
* System_Preferences
* System_World
It is planned to allow swapping out a system of a given category with a different one that implements that system's interface, such as a specialized graphics or world class.