## Overview
Density of comment lines = Comment lines / (Lines of code + Comment lines) * 100

With such a formula:

-50% means that the number of lines of code equals the number of comment lines
- 100% means that the file only contains comment lines

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/CommentsPercent_SonarCube4.5/MeasureDiagram.png)
## Measure Architecture
### Measure Type DirectMeasure
### Scope : SonarCube
Value|Type|Default|Description
-----|----|-------|-----------
ServerURL|string||Url of the SonarCube  4.5 Server.
Login|string||Login for the SonarCube  Server.
Password|string||Password for the SonarCube  Server.
ProjectKey|string||SonarCube project key. All collected measures will be apply to this specified project.
### Data Model : Numeric
Value|Type|Description
-----|----|-----------
value|double|Value of measurement.
postDate|date|Date of  measurement collect.
### Algorithmes
This metric is a proxy for the SonarCube 4.5 tool