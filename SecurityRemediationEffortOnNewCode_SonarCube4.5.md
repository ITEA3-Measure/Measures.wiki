## Overview
Effort to fix all vulnerability issues. The measure is stored in minutes in the DB on the code changed in the leak period.
![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/SecurityRemediationEffortOnNewCode_SonarCube4.5/MeasureDiagram.png
## Measure Architecture
### Measure Type DirectMeasure
### Scope : SonarCube
Value|Type|Default|Description
-----|----|-------|-----------
ServerURL|string||
Login|string||
Password|string||
ProjectKey|string||
### Data Model : Numeric
Value|Type|Description
-----|----|-----------
value|double|Value of measurement.
postDate|date|Date of  measurement collect.
