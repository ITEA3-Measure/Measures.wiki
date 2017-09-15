## Overview
This plugins computes the Network Response Time as computed by the MMT. This tool computes this value for each detected flow as the time (in milliseconds) between the first packet from client to server and its response from server to client, i.e. the RTT. The plugin will rely on the aggregation framework of MongoDB to compute the average Network Response Time of the flows in the last completed minute.

[![MeasureDiagram1.png](https://s27.postimg.org/ieyyyxhj7/Measure_Diagram1.png)](https://postimg.org/image/4y20g277j/)
## Measure Architecture
### Type : Direct Measure

### Scope
Value|Type|Default|Description
-----|----|-------|----
mmtdbhostname |String|localhost|Name of the host where the MMT database is hosted
mmtdbportname |Integer| 27017 |Port on the MMT database host to connect the plugin.


### Data Model
???

Value|Type|Description
-----|----|-----------
value|Integer| Description


## Algorithms
This algorithm performs aggregation of the data using MongoDB aggregation engine to compute the average network response time.

