## Overview
Ratio between the cost to develop the software and the cost to fix it. The Technical Debt Ratio formula is:

	Remediation cost / Development cost 

Which can be restated as:

	Remediation cost / (Cost to develop 1 line of code * Number of lines of code)

The value of the cost to develop a line of code is 0.06 days.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/TechnicalDebtRatio_SonarCube4.5/MeasureDiagram.png)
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