## Overview
Density of comment lines = Comment lines / (Lines of code + Comment lines) * 100

With such a formula:

-50% means that the number of lines of code equals the number of comment lines
- 100% means that the file only contains comment lines

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/CommentsPercentBySonarCube/MeasureDiagram.png)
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