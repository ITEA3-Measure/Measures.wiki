## Overview
Number of unit tests that have failed with an unexpected exception.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/UnitTestFailures_SonarCube4.5/MeasureDiagram.png)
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
postDate|date|Date of  measurement collect.
value|double|Value of measurement.
### Algorithmes
This metric is a proxy for the SonarCube 4.5 tool