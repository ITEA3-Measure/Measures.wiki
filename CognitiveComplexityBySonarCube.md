## Overview
How hard it is to understand the code's control flow. Seehttps://www.sonarsource.com/resources/white-papers/cognitive-complexity.html for complete description of the mathematical model applied to compute this measure.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/CognitiveComplexityBySonarCube/MeasureDiagram.png)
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