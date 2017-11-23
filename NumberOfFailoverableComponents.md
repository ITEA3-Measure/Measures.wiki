## Overview
Count the number of  Component type annotated @Failoverable
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/NumberOfFailoverableComponents/MeasureDiagram.png)
## Measure Architecture
### Measure Type CountingMeasure
### Scope : Hawk
Value|Type|Default|Description
-----|----|-------|-----------
repository|string|*|
instanceName|string||
serverUrl|string|http://localhost:8080/thrift/hawk/tuple|
### Data Model : Numeric
Value|Type|Description
-----|----|-----------
value|integer|
### Algorithmes
This metric is a proxy for the SonarCube 4.5 tool