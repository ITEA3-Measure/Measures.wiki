## Overview
On a given line of code, Line coverage simply answers the following question: Has this line of code been executed during the execution of the unit tests?. It is the density of covered lines by unit tests
Restricted to new / updated source code.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/LineCoverageOnNewCode_SonarCube4.5/MeasureDiagram.png)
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