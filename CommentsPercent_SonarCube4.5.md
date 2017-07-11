## Overview
Density of comment lines = Comment lines / (Lines of code + Comment lines) * 100

With such a formula:

-50% means that the number of lines of code equals the number of comment lines
- 100% means that the file only contains comment lines
![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/CommentsPercent_SonarCube4.5/MeasureDiagram.png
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
