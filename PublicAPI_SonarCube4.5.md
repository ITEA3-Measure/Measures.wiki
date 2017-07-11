## Overview
Public classes, interfaces, methods, constructors, annotations and attributes.

The following objects are excluded:

    static final attribute
    method with @Override annotation
    empty constructor with no parameters

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/PublicAPI_SonarCube4.5/MeasureDiagram.png)
## Measure Architecture
### Measure Type metadata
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