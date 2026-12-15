# Glucose Monitoring - HL7 FHIR Implementation Guide: Glucose Monitoring v1.0.0

## Glucose Monitoring

### Content

This Implementation Guide contains the specifications for the exchange of glucose monitoring and diabetes-related data in Belgium.

The guide is structured into the following main sections:

**Guidance:** Provides contextual information and guidance on the scope and use of the specifications.

**Artifacts:** Contains the FHIR conformance resources defined by this Implementation Guide, including:

* **Logical Models**, providing business-oriented representations of the data exchanged;
* **Profiles**, defining constraints on FHIR resources used for glucose monitoring;
* **Value Sets**, defining the coded values used by the profiles;
* **Naming Systems**, defining identifiers used within the specifications;
* **Examples**, illustrating how the specifications can be implemented in concrete use cases.

**Downloads:** Provides downloadable representations and supporting material for the Implementation Guide.

The top menu provides direct access to these sections. A [Table of Contents](toc.md) is also available with the complete content of the Implementation Guide.

### Dependencies

This IG builds upon:

### Cross Version Analysis

This is an R4 IG. None of the features it uses are changed in R4B, so it can be used as is with R4B systems. Packages for both [R4 (hl7.fhir.be.glucose-monitoring.r4)](../package.r4.tgz) and [R4B (hl7.fhir.be.glucose-monitoring.r4b)](../package.r4b.tgz) are available. 

### Intellectual Property Considerations

This IG is published under a public domain license; however, it references code systems with additional restrictions:

This publication includes IP covered under the following statements.

* For information purposes. The list of sensor types and identification codes is maintained by INAMI and may be updated regularly.

* [BeCSDiabetesDeviceType](CodeSystem-be-cs-diabetes-device-type.md): [BeExtDeviceType](StructureDefinition-be-ext-device-type.md), [BeModelDiagnosticReportDiabetes](StructureDefinition-BeModelDiagnosticReportDiabetes.md)... Show 6 more, [BeVSDiabetesDeviceType](ValueSet-be-vs-diabetes-device-type.md), [Bundle/uc52-bundle](Bundle-uc52-bundle.md), [Bundle/uc53-bundle](Bundle-uc53-bundle.md), [Device/uc53-device](Device-uc53-device.md), [DiagnosticReport/uc52-pdfonly](DiagnosticReport-uc52-pdfonly.md) and [DiagnosticReport/uc53-pdf-derived](DiagnosticReport-uc53-pdf-derived.md)


* The UCUM codes, UCUM table (regardless of format), and UCUM Specification are copyright 1999-2009, Regenstrief Institute, Inc. and the Unified Codes for Units of Measures (UCUM) Organization. All rights reserved. [https://ucum.org/trac/wiki/TermsOfUse](https://ucum.org/trac/wiki/TermsOfUse)

* [Unified Code for Units of Measure (UCUM)](http://hl7.org/fhir/uv/xver-r5.r4/0.1.0/CodeSystem-v3-ucum.html): [Bundle/uc53-bundle](Bundle-uc53-bundle.md), [Observation/uc53-observation-coefficient-of-variation](Observation-uc53-observation-coefficient-of-variation.md)... Show 7 more, [Observation/uc53-observation-data-captured](Observation-uc53-observation-data-captured.md), [Observation/uc53-observation-days-sensor-worn](Observation-uc53-observation-days-sensor-worn.md), [Observation/uc53-observation-tar-high](Observation-uc53-observation-tar-high.md), [Observation/uc53-observation-tar-very-high](Observation-uc53-observation-tar-very-high.md), [Observation/uc53-observation-tbr-low](Observation-uc53-observation-tbr-low.md), [Observation/uc53-observation-tbr-very-low](Observation-uc53-observation-tbr-very-low.md) and [Observation/uc53-observation-tir](Observation-uc53-observation-tir.md)


* This material contains content that is copyright of SNOMED International. Implementers of these specifications must have the appropriate SNOMED CT Affiliate license - for more information contact [https://www.snomed.org/get-snomed](https://www.snomed.org/get-snomed) or [info@snomed.org](mailto:info@snomed.org).

* [SNOMED Clinical Terms&reg; (SNOMED CT&reg;)](http://hl7.org/fhir/R4/codesystem-snomedct.html): [BeDiagnosticReportDiabetes](StructureDefinition-be-diagnostic-report-diabetes.md), [BeModelDiagnosticReportDiabetes](StructureDefinition-BeModelDiagnosticReportDiabetes.md)... Show 20 more, [BeModelObservationDiabetes](StructureDefinition-BeModelObservationDiabetes.md), [BeObservationDiabetes](StructureDefinition-be-observation-diabetes.md), [BeVSDiabetesObservationCategory](ValueSet-be-vs-diabetes-observation-category.md), [BeVSDiabetesObservationCode](ValueSet-be-vs-diabetes-observation-code.md), [BeVSDiabetesReportCategory](ValueSet-be-vs-diabetes-report-category.md), [BeVSDiabetesReportCode](ValueSet-be-vs-diabetes-report-code.md), [Bundle/uc52-bundle](Bundle-uc52-bundle.md), [Bundle/uc53-bundle](Bundle-uc53-bundle.md), [Composition/uc52-composition](Composition-uc52-composition.md), [Composition/uc53-composition](Composition-uc53-composition.md), [DiagnosticReport/uc52-pdfonly](DiagnosticReport-uc52-pdfonly.md), [DiagnosticReport/uc53-pdf-derived](DiagnosticReport-uc53-pdf-derived.md), [Observation/uc53-observation-coefficient-of-variation](Observation-uc53-observation-coefficient-of-variation.md), [Observation/uc53-observation-data-captured](Observation-uc53-observation-data-captured.md), [Observation/uc53-observation-days-sensor-worn](Observation-uc53-observation-days-sensor-worn.md), [Observation/uc53-observation-tar-high](Observation-uc53-observation-tar-high.md), [Observation/uc53-observation-tar-very-high](Observation-uc53-observation-tar-very-high.md), [Observation/uc53-observation-tbr-low](Observation-uc53-observation-tbr-low.md), [Observation/uc53-observation-tbr-very-low](Observation-uc53-observation-tbr-very-low.md) and [Observation/uc53-observation-tir](Observation-uc53-observation-tir.md)


