## Overview
NCE is the total number of events interfaces in the java Modelio model. Events are produced from lower to upper layers. They reflect the functional richness of the sensors but also of the data produced by the data fusion process.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/NumberOfComponentEvents/MeasureDiagram.png)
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