## Overview
This plugins computes the Application Response Time as computed by the MMT. This tool computes this value as the time (in milliseconds) between the first packet from client to server, and the last packet from server to client. The plugin will rely on the aggregation framework of MongoDD to compute the average Response Time of the flows in the last completed minute.

[![MMT-diagram-doub-doub.png](https://s26.postimg.org/5vimnjfs9/MMT-diagram-doub-doub.png)](https://postimg.org/image/3qy9mge5h/)
## Measure Architecture
### Type : Direct Measure

### Scope
Value|Type|Default|Description
-----|----|-------|----
mmtdbhostname |String|localhost|Name of the host where the MMT database is hosted
mmtdbportname |Integer| 27017 |Port on the MMT database host to connect the plugin.


### Data Model
Value|Type|Description
-----|----|-----------
value|Double| The average response time of the flows in the last 60 seconds.
averageAppResponseTime|Double| The average response time of the flows in the last 60 seconds.


## Algorithms
This algorithm performs aggregation of the data using MongoDB aggregation engine to compute the average response time.

