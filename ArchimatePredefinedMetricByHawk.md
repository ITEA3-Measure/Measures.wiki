## Overview
 Provides a number of predefined complex queries for an archimate repository : 
    * Avg_ImportanceScore.eol
    * NumberOfBusinessElements.eol
    * Max_ImportanceScore.eol
    * NumberOfTechnologyElements.eol
    * Median_ImportanceScore.eol
    * Quartile1_ImportanceScore.eol
    * Min_ImportanceScore.eol
    * Quartile3_ImportanceScore.eol
    * NumberOfApplicationElements.eol

![MeasureDiagram.png](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/predefined-archimate-metrics/MeasureDiagram.png)
## Measure Architecture
### Type : Direct Measure

### Scope
Value|Type|Default|Description
-----|----|-------|----
serverUrl|string|http://localhost:8080/thrift/hawk/tuple|Hawk Server
instanceName|string||Hawk running instance name
repository|string|*|Repository containing the models to query. '*' indicates to query all repositories.
defaultNamespaces|string|modelio://Modeliosoft.Archimate/1.0.03|Default name space to use in case model type name is present in multiple metamodels.
queryName|string|Avg_ImportanceScore.eol|Name of the predefined EOL query


### Data Model

Value|Type|Description
-----|----|-----------
value|Double| Description


## Algorithms
This metric is a proxy for the Hawk tool


