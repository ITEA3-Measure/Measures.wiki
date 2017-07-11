## Overview
On each line of code containing some boolean expressions, the condition coverage simply answers the following question: 'Has each boolean expression been evaluated both to true and false?'. This is the density of possible conditions in flow control structures that have been followed during unit tests execution.
Restricted to new / updated source code.
![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/ConditionCoverageOnNewCode_SonarCube4.5/MeasureDiagram.png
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
postDate|date|Date of  measurement collect.
value|double|Value of measurement.
