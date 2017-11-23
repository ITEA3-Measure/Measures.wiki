## Overview
Generic measure for SonarCube Tool whic agregate all specific SonarCube measures.

![MeasureDiagram](https://raw.githubusercontent.com/ITEA3-Measure/Measures/master/SonarCubeAnalysis/MeasureDiagram.png)
## Measure Architecture
### Measure Type DirectMeasure
### Scope : SonarCube
Value|Type|Default|Description
-----|----|-------|-----------
ServerURL|string||
Login|STRING||
Password|PASSWORD||
ProjectKey|string||
### Data Model : SonarCubeMeasureList
Value|Type|Description
-----|----|-----------
complexity|double|
cognitive_complexity|double|
class_complexity|double|
file_complexity|double|
function_complexity|double|
comment_lines|double|
comment_lines_density|double|
public_documented_api_density|double|
public_undocumented_api|double|
commented_out_code_lines|double|
duplicated_files|double|
duplicated_lines|double|
duplicated_lines_density|double|
new_violations|double|
new_blocker_violations|double|
new_critical_violations|double|
new_major_violations|double|
new_minor_violations|double|
new_info_violations|double|
violations|double|
blocker_violations|double|
critical_violations|double|
major_violations|double|
minor_violations|double|
info_violations|double|
false_positive_issues|double|
open_issues|double|
confirmed_issues|double|
reopened_issues|double|
code_smells|double|
new_code_smells|double|
sqale_rating|double|
sqale_index|double|
new_technical_debt|double|
sqale_debt_ratio|double|
new_sqale_debt_ratio|double|
alert_status|double|
quality_gate_details|double|
bugs|double|
new_bugs|double|
reliability_rating|double|
reliability_remediation_effort|double|
new_reliability_remediation_effort|double|
vulnerabilities|double|
new_vulnerabilities|double|
security_rating|double|
security_remediation_effort|double|
new_security_remediation_effort|double|
classes|double|
directories|double|
files|double|
lines|double|
ncloc|double|
ncloc_language_distribution|double|
functions|double|
projects|double|
public_api|double|
statements|double|
branch_coverage|double|
new_branch_coverage|double|
branch_coverage_hits_data|double|
conditions_by_line|double|
covered_conditions_by_line|double|
coverage|double|
new_coverage|double|
line_coverage|double|
new_line_coverage|double|
coverage_line_hits_data|double|
lines_to_cover|double|
new_lines_to_cover|double|
skipped_tests|double|
uncovered_conditions|double|
new_uncovered_conditions|double|
uncovered_lines|double|
new_uncovered_lines|double|
tests|double|
test_execution_time|double|
test_errors|double|
test_failures|double|
test_success_density|double|
### Algorithmes
This metric is a proxy for the SonarCube 4.5 tool