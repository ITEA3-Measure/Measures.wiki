## Overview
MMT has the capability of classify the flows depending on the protocol or application they carry. This plugin will compute the number of unique protocols detected by MMT, using the aggregation framework of MongoDB.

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
This algorithm will aggregate the information using the MongoDB aggregation framework to compute the number of unique protocols detected.

