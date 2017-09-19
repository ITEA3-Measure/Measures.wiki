## Overview
This plugin will compute the number of downloaded packets as seen by MMT during the last completed minute. This tool computes this value for each detected flow, counting the number of both downloaded and uploaded packets on the flow. The plugin will rely on the aggregation framework of MongoDB to compute the total amount of downloaded packets in the flows present in the last minute.

[![MMT-diagram-int-int-int.png](https://s26.postimg.org/jdu4dkhbd/MMT-diagram-int-int-int.png)](https://postimg.org/image/rjc6bq5k5/)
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
value|Integer| The amount of downloaded packets (from destination to source IP of every flow) in the last 60 seconds.
downloadPackets|Integer| The amount of downloaded packets (from destination to source IP of every flow) in the last 60 seconds.
uploadPackets|Integer| The amount of uploaded packets (from source to destination IP of every flow) in the last 60 seconds.


## Algorithms
This algorithm performs aggregation of the data using MongoDB aggregation engine to compute the total number of downloaded packets.

