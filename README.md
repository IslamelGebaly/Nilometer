# Nilometer

Turn Excel health data into HL7 FHIR R4 resources.

An AWS Glue-like data crawler that will search, validate, and map Excel columns into FHIR resources.
Starting with patients, we will validate every resource with HL7's official validator.
Rows and columns that can't be converted are reported.

**Status:** early. `Patient` only. Columns are matched by a fixed mapping
for now; automatic detection is in progress.

**Data:** synthetic only. Never commit real patient data.
