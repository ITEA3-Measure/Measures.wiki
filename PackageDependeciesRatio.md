## Overview
The average number of dependencies from a package.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/PackageDependeciesRatio/MeasureDiagram.png)
## Measure Architecture
### Measure Type metadata
### Scope : Hawk
Value|Type|Default|Description
-----|----|-------|-----------
repository|string|*|
instanceName|string||
serverUrl|string|http://localhost:8080/thrift/hawk/tuple|
### Data Model : Double
Value|Type|Description
-----|----|-----------
value|double|
### Algorithmes
This metric is a proxy for the SonarCube 4.5 tool