## Overview
State of the Quality Gate associated to your Project. Possible values are : ERROR, WARN, OK

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/QualityGateStatusBySonarCube/MeasureDiagram.png)
## Measure Architecture
### Measure Type DirectMeasure
### Scope : SonarCube
Value|Type|Default|Description
-----|----|-------|-----------
ServerURL|string||
Login|STRING||
Password|PASSWORD||
ProjectKey|string||
### Data Model : Numeric
Value|Type|Description
-----|----|-----------
value|double|
### Algorithmes
This metric is a proxy for the SonarCube 4.5 tool