## Overview
Number of new issues with severity being blocker, critical, major, minor or info.uplications.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/NewIssuesBySeverityBySonarCube/MeasureDiagram.png)
## Measure Architecture
### Measure Type DirectMeasure
### Scope : SonarCubeSeverity
Value|Type|Default|Description
-----|----|-------|-----------
ServerURL|string||
Login|string||
Password|string||
ProjectKey|string||
Severity|string||
### Data Model : Numeric
Value|Type|Description
-----|----|-----------
value|double|
### Algorithmes
This metric is a proxy for the SonarCube 4.5 tool