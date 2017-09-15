## Overview
Using its Deep Packet Inspection Engine, MMT is capable of detecting the IPs of each flow in the network. This plugin assumes each user is associated with a single IP, therefore it computes the number of unique users as the number of connected IPs in the last completed minutes.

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
This algorithm will aggregate the information using the MongoDB aggregation framework to compute the number of unique users (IPs) in the network.

