## Overview
This plugins determined the number of connected countries as seen by MMT during the last minute. This plugin is capable of including either the countries corresponding to the source or the destination IPs by using the scope variable described below. Only one of these variables must be set to true, depending on the network configuration (and context) where the MMT Probe was deployed. If none or both of this scope variables are set to true, the behaviour of the plugin is undefined

[![MMT-diagram-int-int-str.png](https://s26.postimg.org/6l60dn5pl/MMT-diagram-int-int-str.png)](https://postimg.org/image/nygasi10l/)
## Measure Architecture
### Type : Direct Measure

### Scope
Value|Type|Default|Description
-----|----|-------|----
mmtdbhostname |String|localhost|Name of the host where the MMT database is hosted
mmtdbportname |Integer| 27017 |Port on the MMT database host to connect the plugin.
includeOriginCountries |Boolean|false|Whether to include the countries of the source IPs or not.
includeDestinationCountries |Boolean| false |Whether to include the countries of the destination IPs or not.


### Data Model
Value|Type|Description
-----|----|-----------
value|Integer| The number of connected countries (either form destination or source IPs) in the last 60 seconds.
totalDestinationCountries|Integer| The number of connected countries (either form destination or source IPs) in the last 60 seconds.
destinationcountries|String| The list of connected countries (either form destination or source IPs) in the last 60 seconds.


## Algorithms
This algorithm performs aggregation of the data using MongoDB aggregation engine to determine which are the connected countries.

