## Overview
Public classes, interfaces, methods, constructors, annotations and attributes.

The following objects are excluded:

    static final attribute
    method with @Override annotation
    empty constructor with no parameters
![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/PublicAPI_SonarCube4.5/MeasureDiagram.png
## Measure Architecture
### Measure Type metadata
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
