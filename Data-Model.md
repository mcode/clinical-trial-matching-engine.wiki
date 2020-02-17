## Clinical Trial Data Model:
* name: string - the simple name of the trial; should be unique and meaningful
* description: string - human readable description of the trial
* source: string - http link for the trial (to provide to the patient)
* library: string - the name of a CQL library that this trial will reference. In most cases this will likely be the mCODE_Libray.cql
* criteria: list<Criteria> - list of prerequisite criteria that a patient should have, in terms of mCODE/FHIR data, in order for the patient to be eligible for the current trial
## Criteria Data Model:
* elementName: string - friendly name of the mCODE/FHIR element in question
* expected: string - friendly name of the expected value for the patient to have
* cql: string - CQL string to fetch data from the patient
* type: string – ‘inclusion’ or ‘exclusion’ are the possible values
## CriteriaEvaluation Data Model:
* elementName: string - friendly name of the mCODE element in question
* expected: string - friendly name of the expected value for the patient to have
* type: string – ‘inclusion’ or ‘exclusion’ are the possible values
* match: boolean (T, F, or null)
* * null means the data from the patient does not exist
## ClinicalTrialResult Data Model:
* name: string - the simple name of the trial; should be unique and meaningful
* description: string – human readable description of the trial
* source: string - http link for the trial (to provide to the patient)
* criteria: list<CriteriaEvaluation> - list of evaluated criteria that a patient should have, in terms of mCODE/FHIR data, in order for the patient to be eligible for the current trial
* result: string – possible values : ‘eligible’, ‘ineligible’, ‘potentially eligible’ 
## PatientTrialMatchResult Data Model:
* name: string - patient name to be displayed
* patientId: int - unique patient identifier from the patient data source (FHIR server)
* matchResult: list <ClinicalTrialResult> -  list of all the clinical trials that have been evaluated with the patient mCODE/FHIR data, along with that trials match results and evaluated eligibility criteria