## Overview
This measure computes the CPU usage by the execution of the JVM and by the whole system which execute the JVM.

[![CpuUsage.png](https://s17.postimg.org/8abw0x533/Cpu_Usage.png)](https://postimg.org/image/8n3a73ncr/)
## Measure Architecture
### Type : Direct Measure
### Data Model
* value : Integer

### Scope
No property
### Depenpendency
No dependency


## Algorithmes
The implementation of that measure uses the library OperatingSystemMxBean to return the CPU usages of the JVM execution and of the entire system executing the JVM. It returns two Double corresponding to the both types of CPU usage computed. Those results are either between 0.0 and 1.0 or a negative value if the CPU usage is not available.

### Execution result
The result of the CpuUsage measure is represented by two numbers associated to the type of CPU usage computed (the JVM and the System).
