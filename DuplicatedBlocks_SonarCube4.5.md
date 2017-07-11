## Overview
Number of duplicated blocks of lines.

For a block of code to be considered as duplicated:

    Non-Java projects:
        There should be at least 100 successive and duplicated tokens.
        Those tokens should be spread at least on:
            30 lines of code for COBOL
            20 lines of code for ABAP
            10 lines of code for other languages

    Java projects:
        There should be at least 10 successive and duplicated statements whatever the number of tokens and lines.

Differences in indentation as well as in string literals are ignored while detecting duplications.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/DuplicatedBlocks_SonarCube4.5/MeasureDiagram.png)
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