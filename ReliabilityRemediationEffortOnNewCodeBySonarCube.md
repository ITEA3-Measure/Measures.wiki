## Overview
Effort to fix all bug issues. The measure is stored in minutes in the DB on the code changed in the leak period.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/ReliabilityRemediationEffortOnNewCodeBySonarCube/MeasureDiagram.png)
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