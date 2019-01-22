# Compilation
Each one of the Measures here stored implement the SMM Interface available in [this link](https://github.com/ITEA3-Measure/SMMMeasureApi). In this sense, the API code has to be downloaded as well. To correctly compile any measure, please do:

* Download the SMM Interface from [https://github.com/ITEA3-Measure/SMMMeasureApi](https://github.com/ITEA3-Measure/SMMMeasureApi).
* Download the Measure to build.
* Compile the SMM interface using Maven.
* Compile the Measure to build using Maven.

It is important to compile the SMM interface BEFORE compiling the measure, otherwise the API dependency will not be resolved correctly.

# Template to be used
[Documentation Template](https://github.com/ITEA3-Measure/Measures/wiki/TemplateMeasure)

# General Category
1. [ClassComplexity Measure](https://github.com/ITEA3-Measure/Measures/wiki/ClassComplexity-Measure)
1. [WeightedClassComplexity Measure](https://github.com/ITEA3-Measure/Measures/wiki/WeightedClassComplexity-measure)
1. [CpuUsage Measure](https://github.com/ITEA3-Measure/Measures/wiki/CpuUsage-Measure)
1. [MemoryUsage Measure](https://github.com/ITEA3-Measure/Measures/wiki/MemoryUsage-Measure)

# Metrics for the Specification phase

### Modelio Requirement Metrics

1. [NumberOfRequirement](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfRequirement)
1. [NumberOfTests](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfTests)
1. [NumberOfBusinessRule](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfBusinessRule)
1. [NumberOfGoals](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfGoals)
1. [NumberOfRisks](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfRisks)
1. [RequirementTracabilityToImplementationIndice](https://github.com/ITEA3-Measure/Measures/wiki/RequirementTracabilityToImplementationIndice)
1. [RequirementTracabilityToTestIndice](https://github.com/ITEA3-Measure/Measures/wiki/RequirementTracabilityToTestIndice)
1. [RequirementCoverageIndice](https://github.com/ITEA3-Measure/Measures/wiki/RequirementCoverageIndice)
1. [RequirementComplexityIndice](https://github.com/ITEA3-Measure/Measures/wiki/RequirementComplexityIndice)
1. [RequirementsSatisfactionQualityIndice](https://github.com/ITEA3-Measure/Measures/wiki/RequirementsSatisfactionQualityIndice)



# Metrics for the Design phase

### Model Quality

1. [SoftwareComponentDecomposition](https://github.com/ITEA3-Measure/Measures/wiki/SoftwareComponentDecomposition)
1. [ClassDependeciesRatio](https://github.com/ITEA3-Measure/Measures/wiki/ClassDependeciesRatio)
1. [PackageDependeciesRatio](https://github.com/ITEA3-Measure/Measures/wiki/PackageDependeciesRatio)
1. [ModelAbstractnessIndex](https://github.com/ITEA3-Measure/Measures/wiki/ModelAbstractnessIndex)
1. [ClassComplexityIndex](https://github.com/ITEA3-Measure/Measures/wiki/ClassComplexityIndex)

### Model Analysis

1. [NumberOfClasses](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfClasses)
1. [NumberOfFields](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfFields)
1. [NumberOfInterfaces](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfInterfaces)
1. [NumberOfMethods](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfMethods)
1. [NumberOfComponent](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfComponent)
1. [NumberOfPackage](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfPackage)
1. [NumberOfUseCase](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfUseCase)
1. [NumberOfActors](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfActors)


### DCNS Components Framework

1. [NumberOfComponentTypes](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfComponentTypes)
1. [NumberOfAggregatedComponents](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfAggregatedComponents)
1. [NumberOfComposedComponents](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfComposedComponents)
1. [NumberOfDataLayers](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfDataLayers)
1. [NumberOfLogicLayers](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfLogicLayers)
1. [NumberOfPresentationLayers](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfPresentationLayers)
1. [NumberOfComponentServices](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfComponentServices)
1. [NumberOfServices](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfServices)
1. [NumberOfComponentEvents](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfComponentEvents)
1. [NumberOfEvents](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfEvents)
1. [NumberOfComponentParameters](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfComponentParameters)
1. [NumberOfParameters](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfParameters)
1. [NumberOfComponentImplementations](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfComponentImplementations)
1. [NumberOfReplicableComponents](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfReplicableComponents)
1. [NumberOfFailoverableComponents](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfFailoverableComponents)
1. [NumberOfSynchronizedComponents](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfSynchronizedComponents)
1. [NumberOfTransactionalComponents](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfTransactionalComponents) 

### DCNS Item Framework 

1. [NumberOfComponentItems](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfComponentItems)
1. [NumberOfEntities](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfEntities)
1. [NumberOfData](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfData)
1. [NumberOfDataIdentifiers](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfDataIdentifiers)
1. [NumberOfRemotablePorts](https://github.com/ITEA3-Measure/Measures/wiki/NumberOfRemotablePorts)

# Metrics for the Development phase

### Version Control
1. [SVNTracker](https://github.com/ITEA3-Measure/Measures/wiki/SVNTracker)
1. [GitHubTracker](https://github.com/ITEA3-Measure/Measures/wiki/GitHubTracker)
1. [DailyGithubCommitCount](https://github.com/ITEA3-Measure/Measures/wiki/DailyGithubCommitCount)
1. [DailySVNCommitCount](https://github.com/ITEA3-Measure/Measures/wiki/DailySVNCommitCount)

# Metrics for the Implementation phase

### SonarCube Code Quality Metrics
1. [ClassComplexityBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ClassComplexityBySonarCube)
1. [ClassesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ClassesBySonarCube)
1. [CodeSmellsBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/CodeSmellsBySonarCube)
1. [CognitiveComplexityBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/CognitiveComplexityBySonarCube)
1. [CommentLinesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/CommentLinesBySonarCube)
1. [CommentedOutLOCBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/CommentedOutLOCBySonarCube)
1. [CommentsPercentBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/CommentsPercentBySonarCube)
1. [ComplexityBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ComplexityBySonarCube)
1. [ConfirmedIssuesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ConfirmedIssuesBySonarCube)
1. [DirectoriesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/DirectoriesBySonarCube)
1. [DuplicatedBlocksBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/DuplicatedBlocksBySonarCube)
1. [DuplicatedFilesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/DuplicatedFilesBySonarCube)
1. [DuplicatedLinesDensityBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/DuplicatedLinesDensityBySonarCube)
1. [DuplicatedLinesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/DuplicatedLinesBySonarCube)
1. [FalsePositiveIssuesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/FalsePositiveIssuesBySonarCube)
1. [FileComplexityBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/FileComplexityBySonarCube)
1. [FilesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/FilesBySonarCube)
1. [IssuesBySeverityBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/IssuesBySeverityBySonarCube)
1. [IssuesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/IssuesBySonarCube)
1. [LinesOfCodePerLanguageBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/LinesOfCodePerLanguageBySonarCube)
1. [LinesOfCodeBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/LinesOfCodeBySonarCube)
1. [LinesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/LinesBySonarCube)
1. [MaintainabilityRatingBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/MaintainabilityRatingBySonarCube)
1. [MethodComplexityBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/MethodComplexityBySonarCube)
1. [MethodsBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/MethodsBySonarCube)
1. [NewCodeSmellsBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/NewCodeSmellsBySonarCube)
1. [NewIssuesBySeverityBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/NewIssuesBySeverityBySonarCube)
1. [NewIssuesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/NewIssuesBySonarCube)
1. [NewVulnerabilitiesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/NewVulnerabilitiesBySonarCube)
1. [OpenIssuesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/OpenIssuesBySonarCube)
1. [ProjectsBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ProjectsBySonarCube)
1. [PublicAPIBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/PublicAPIBySonarCube)
1. [PublicDocumentedAPIBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/PublicDocumentedAPIBySonarCube)
1. [PublicUndocumentedAPIBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/PublicUndocumentedAPIBySonarCube)
1. [QualityGateDetailsBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/QualityGateDetailsBySonarCube)
1. [QualityGateStatusBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/QualityGateStatusBySonarCube)
1. [ReopenedIssuesBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ReopenedIssuesBySonarCube)
1. [SecurityRatingBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/SecurityRatingBySonarCube)
1. [SecurityRemediationEffortOnNewCodeBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/SecurityRemediationEffortOnNewCodeBySonarCube)
1. [SecurityRemediationEffortBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/SecurityRemediationEffortBySonarCube)
1. [StatementsBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/StatementsBySonarCube)
1. [TechnicalDebtOnNewCodeBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/TechnicalDebtOnNewCodeBySonarCube)
1. [TechnicalDebtRatioOnNewCodeBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/TechnicalDebtRatioOnNewCodeBySonarCube)
1. [TechnicalDebtRatioBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/TechnicalDebtRatioBySonarCube)
1. [TechnicalDebtBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/TechnicalDebtBySonarCube)
1. [BugsBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/BugsBySonarCube)
1. [NewBugsBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/NewBugsBySonarCube)
1. [ReliabilityRatingBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ReliabilityRatingBySonarCube)
1. [ReliabilityRemediationEffortBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ReliabilityRemediationEffortBySonarCube)
1. [ReliabilityRemediationEffortOnNewCodeBySonarCube](https://github.com/ITEA3-Measure/Measures/wiki/ReliabilityRemediationEffortOnNewCodeBySonarCube)
1. [SonarCubeAnalysis](https://github.com/ITEA3-Measure/Measures/wiki/SonarCubeAnalysis)


# Metrics for the Testing phase

### SonarCube Testing Metrics

1. [ConditionCoverage_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/ConditionCoverage_SonarCube4.5)
1. [ConditionCoverageOnNewCode_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/ConditionCoverageOnNewCode_SonarCube4.5)
1. [ConditionCoverageHits_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/ConditionCoverageHits_SonarCube4.5)
1. [ConditionsByLine_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/ConditionsByLine_SonarCube4.5)
1. [CoveredConditionsByLine_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/CoveredConditionsByLine_SonarCube4.5)
1. [Coverage_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/Coverage_SonarCube4.5)
1. [CoverageOnNewCode_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/CoverageOnNewCode_SonarCube4.5)
1. [LineCoverage_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/LineCoverage_SonarCube4.5)
1. [LineCoverageOnNewCode_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/LineCoverageOnNewCode_SonarCube4.5)
1. [LineCoverageHits_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/LineCoverageHits_SonarCube4.5)
1. [LinesToCover_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/LinesToCover_SonarCube4.5)
1. [LinesToCoverOnNEwCode_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/LinesToCoverOnNEwCode_SonarCube4.5)
1. [SkippedUnitTests_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/SkippedUnitTests_SonarCube4.5)
1. [UncoveredConditions_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UncoveredConditions_SonarCube4.5)
1. [UncoveredConditionsOnNewCode_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UncoveredConditionsOnNewCode_SonarCube4.5)
1. [UncoveredLines_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UncoveredLines_SonarCube4.5)
1. [UncoveredLinesOnNewCode_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UncoveredLinesOnNewCode_SonarCube4.5)
1. [UnitTests_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UnitTests_SonarCube4.5)
1. [UnitTestsDuration_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UnitTestsDuration_SonarCube4.5)
1. [UnitTestErrors_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UnitTestErrors_SonarCube4.5)
1. [UnitTestFailures_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UnitTestFailures_SonarCube4.5)
1. [UnitTestSuccessDensityPercent_SonarCube4.5](https://github.com/ITEA3-Measure/Measures/wiki/UnitTestSuccessDensityPercent_SonarCube4.5)


# Metrics for the Production phase
1. [MMT-Anomalies](https://github.com/ITEA3-Measure/Measures/wiki/MMT-Anomalies)
1. [MMT-AppRespTime](https://github.com/ITEA3-Measure/Measures/wiki/MMT-AppRespTime)
1. [MMT-Bandwidth](https://github.com/ITEA3-Measure/Measures/wiki/MMT-Bandwidth)
1. [MMT-ConnectedDevices](https://github.com/ITEA3-Measure/Measures/wiki/MMT-ConnectedDevices)
1. [MMT-Countries](https://github.com/ITEA3-Measure/Measures/wiki/MMT-Countries)
1. [MMT-NetRespTime](https://github.com/ITEA3-Measure/Measures/wiki/MMT-NetRespTime)
1. [MMT-Packets](https://github.com/ITEA3-Measure/Measures/wiki/MMT-Packets)
1. [MMT-ParallelSessions](https://github.com/ITEA3-Measure/Measures/wiki/MMT-ParallelSessions)
1. [MMT-SecurityIncidents](https://github.com/ITEA3-Measure/Measures/wiki/MMT-SecurityIncidents)
1. [MMT-UniqueProtocols](https://github.com/ITEA3-Measure/Measures/wiki/MMT-UniqueProtocols)
1. [MMT-UniqueUsers](https://github.com/ITEA3-Measure/Measures/wiki/MMT-UniqueUsers)


# Metrics for Enterprise Architecture 

### Metrics for Modelio Archimate Models By Hawk
1. [ArchimateTextfieldDefinedMetricByHawk](https://github.com/ITEA3-Measure/Measures/wiki/ArchimateTextfieldDefinedMetricByHawk)
1. [ArchimatePredefinedMetricByHawk](https://github.com/ITEA3-Measure/Measures/wiki/ArchimatePredefinedMetricByHawk)
1. [ArchimateNumberOfImportantElementsByHawk](https://github.com/ITEA3-Measure/Measures/wiki/ArchimateNumberOfImportantElementsByHawk)
