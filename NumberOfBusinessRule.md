## Overview
Total number of Business Rule defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/NumberOfBusinessRule/MeasureDiagram.png)
## Measure Architecture
### Measure Type CountingMeasure
### Scope : Hawk
Value|Type|Default|Description
-----|----|-------|-----------
serverUrl|string|http://localhost:8080/thrift/hawk/tuple|
instanceName|string||
repository|string|*|
### Data Model : Numeric
Value|Type|Description
-----|----|-----------
value|integer|
### Algorithmes
This metric is a proxy for the SonarCube 4.5 tool