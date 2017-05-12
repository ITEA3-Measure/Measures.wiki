## Overview
This measure computes the memory usage of the heap, memory reserved for the objects allocation by the JVM and the memory usage used by the JVM for its execution (the heap memory excluded).
[![MemoryUsage.png](https://s9.postimg.org/ad02lg15r/Memory_Usage.png)](https://postimg.org/image/g16dcc5i3/)
## Measure Architecture
### Type : Direct Measure
### Data Model
* value : Integer

### Scope
No property
### Depenpendency
No dependency


## Algorithmes
The implementation of that measure uses the library MemoryMxBean to return the memories usages for the JVM execution. It returns two Long corresponding to the amount of the different memories used in bytes.
### Execution result
The result of the MemoryUsage measure is represented by two numbers associated of the type of memory usage computed (the Heap and the JVM).
