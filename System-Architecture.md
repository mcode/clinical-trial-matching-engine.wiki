[[https://github.com/mcode/clinical-trial-matching-engine/blob/master/images/ctm_architecture.png|alt=ctm_architecture]]

##### 1 mCODE CQL Library – as used in Pathways
##### 2 Clinical trials database – manually curated into entries conforming to the ClinicalTrial data model (described in subsequent slide) 
##### 3 Clinical trials – manually chosen from clinicaltrials.gov. There should be a standard representation for eligibility criteria that the engine should take in and then convert to CQL statements, but in the first iteration, we will manually curate CQL statements from the eligibility criteria of the clinical trials 
##### 4 CQL Extractor – adapted from pathways
##### 5 CQL Converter – completely adopted from pathways
##### 6 EML Executor – completely adopted from pathways
##### 7 Match Evaluator – adapted from pathways pathway locator (will need significant extension for out use case)
##### 8 FHIR Server – moonshot-dev R4 FHIR server
##### 9 Web UI – SMART on FHIR React Template (from github)
