## Overview
Number of physical lines that contain at least one character which is neither a whitespace or a tabulation or part of a comment.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/LinesOfCodeBySonarCube/MeasureDiagram.png)
## Measure Architecture
### Measure Type metadata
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