## Overview
Density of public documented API = (Public API - Public undocumented API) / Public API * 100

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/PublicDocumentedAPIBySonarCube/MeasureDiagram.png)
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