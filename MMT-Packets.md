## Overview
This plugin will compute the number of downloaded packets as seen by MMT during the last completed minute. This tool computes this value for each detected flow, counting the number of both downloaded and uploaded packets on the flow. The plugin will rely on the aggregation framework of MongoDB to compute the total amount of downloaded packets in the flows present in the last minute.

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
This algorithm performs aggregation of the data using MongoDB aggregation engine to compute the total number of downloaded packets.

