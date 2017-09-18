## Overview
This plugins collects the number of detected anomalies on the network by MMT. MMT will monitor the network asynchronously, generating reports of detected anomalies. This plugin will access the MMT database to compute the number of anomalies detected on the network during the last completed minute.

[![MMT-diagram.png](https://s26.postimg.org/5bd43find/MMT-diagram.png)](https://postimg.org/image/7362yc205/)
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
value|Integer| The number of anomalies detected by MMT.


## Algorithms
This algorithm performs aggregation of the data using MongoDB aggregation engine to compute the number of anomalies.

