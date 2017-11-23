## Overview
Ratio between the cost to develop the code changed in the leak period and the cost of the issues linked to it.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/TechnicalDebtRatioOnNewCodeBySonarCube/MeasureDiagram.png)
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