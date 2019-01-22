## Overview
Generic Archimate Metric. The measured value is defined by EOL query in the text field.

![MeasureDiagram1.png](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/archimate-number-of-important-elements/MeasureDiagram.png)
## Measure Architecture
### Type : Direct Measure

### Scope
Value|Type|Default|Description
-----|----|-------|----
serverUrl|string|http://localhost:8080/thrift/hawk/tuple|Hawk Server
instanceName|string||Hawk running instance name
repository|string|*|Repository containing the models to query. '*' indicates to query all repositories.
defaultNamespaces|string|modelio://Modeliosoft.Archimate/1.0.03|Default name space to use in case model type name is present in multiple metamodels.


### Data Model

Value|Type|Description
-----|----|-----------
value|Integer| Description


## Algorithms
This metric is a proxy for the Hawk tool


