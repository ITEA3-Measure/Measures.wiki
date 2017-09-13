## Overview
This plugins computes the Application Response Time as computed by the MMT. This tool computes this value as the time (in milliseconds) between the first packet from client to server, and the last packet from server to client. The plugin will rely on the aggregation framework of MongoDD to compute the average Response Time of the flows in the last completed minute.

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
This algorithm performs aggregation of the data using MongoDB aggregation engine to compute the average response time.

