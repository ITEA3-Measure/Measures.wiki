## Overview
Public classes, interfaces, methods, constructors, annotations and attributes.

The following objects are excluded:

    static final attribute
    method with @Override annotation
    empty constructor with no parameters

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/PublicAPIBySonarCube/MeasureDiagram.png)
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