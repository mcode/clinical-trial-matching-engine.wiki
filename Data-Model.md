## Data Flow

The data provided comes from a FHIR server and put into a collection bundle along with a set of FHIR Parameters that come from user input. 

### FHIR Bundle

Here is an example of the format of the FHIR Bundle that is provided to the service for creation of the clinical trial matching API request. 

```json
 {
	 "resourceType": "Bundle",
	 "type": "collection",
	 "entry": [
		 {
			 "resource": {
				 "resourceType": "Parameters",
				 "parameter": [
					{
						"name": "zipCode",
						"valueString": *zipcode*
					},
					{
						 "name": "travelRadius",
						 "valueString": *travelRadius*
					},
					{
						 "name": "phase",
						 "valueString": *phase*
					},
					{
						 "name": "recruitmentStatus",
						 "valueString": *recruitmentStatus*
					}
				]
			}
		},
		{
			"resource": {
				"resourceType": "Patient",
				"id": *id*,
				...
			}
		},
		{
			"resource": {
				"resourceType": "Condition",
				"id": *id*,
				...
			}
		},
		{
			"resource": {
				"resourceType": "Immunization",
				"id": *id*,
				...
			}
		},
		{
			"resource": {
				"resourceType": "Encounter",
				"id": *id*,
				...
			}
		}]
}
```
For more information on the FHIR specifications, please visit these links

 - [FHIR Parameters](https://www.hl7.org/fhir/parameters.html)
 - [FHIR Patient](https://www.hl7.org/fhir/patient.html)
 - [FHIR Condition](https://www.hl7.org/fhir/condition.html)
 - [FHIR Immunization](https://www.hl7.org/fhir/immunization.html)
 - [FHIR Encounter](https://www.hl7.org/fhir/encounter.html)
 -  [mCODE](http://hl7.org/fhir/us/mcode/)

### FHIR ResearchStudy

Once the data has been pulled from the FHIR Bundle and sent to the trial matching service, the results need to be converted into a FHIR searchset bundle before being return the to the engine. Here is an example of the structure of the searchset bundle

 - Bundle
	 - type: "searchset"
	 - entry
		 - resource
			 - resourceType: "ResearchStudy"
			 - id: *1*
			 - title: *title*
			 - status: *status*
			 - identifier
				 - system: *system*
				 - value: *nct-id*
				 - use: *official*
			 - phase
				 - coding
					 - system: *system*
					 - code: *code*
					 - display: *display*
				 - text: *phase*
			 - category
				 - text: *category*
			 - objective
				 - name: *name*
			 - condition
				 - text: *condition1*
			 - condition
				 - text: *condition2*
			 - keyword
				 - text: *keyword1*
			 - keyword
				 - text: *keyword2*
			 - contact
				 - name: *contactName*
				 - telecom
					 - system: *phone*
					 - value: *phoneNumber*
					 - use: *work*
				 - telecom
					 - system: *email*
					 - value: *emailAddress*
					 - use: *work*
			 - location
				 - text: *location1*
			 - location 
				 - text: *location2*
			 - sponsor
				 - reference: *#org0*
				 - type: "Organization"
			 - principalInvestigator
				 - reference: *#practitioner0*
				 - type: "Practitioner"
			 - site
				 - reference: *#location0-0*
				 - type: "Location"
			 - site
				 - reference: *#location0-1*
				 - type: "Location"
			 - enrollment:
				 - reference: *#group0*
				 - type: "Group"
				 - display: *inclusion/exclusion criteria*
			 - 
			 - description: *description*
			 - arm
				 - name: *name*
				 - type
					 - text: *type*
				 - description: *description*
			 - arm 
				 - name: *name*
				 - type
					 - text: *type*
				 - description: *description*
			 - contained
				 - resourceType: "Group"
				 - id: *group0*
				 - type: *person*
				 - actual: *false*
			 - contained
				 - resourceType: "Organization"
				 -	id: *org0*
				 -	name: *name*
			 -	contained
				 -	resourceType: "Practitioner"
				 -	id: *practitioner0*
				 -	name
					 -	use: *official*
					 -	text: *name*
			 -	contained
				 -	resourceType: "Location"
				 -	id: *location0-0*
				 -	name: *name*
				 -	telecom
					 -	system: "email"
					 -	value: *email*
					 -	use: "work"
				 -	telecom
					 -	system: "phone"
					 -	value: *phoneNumber*
					 -	use: "work"
				 -	position
					 -	latitude: *latitude*
					 -	longitude: *longitude*
			 -	contained
				 -	resourceType: "Location"
				 -	id: *location0-1*
				 - name: *name*
				 - position
					 - latitude: *latitude*
					 - longitude: *longitude*
		 - search
			 - mode: *match*
			 - score: *score*
	 - entry
		 - resource
			 - resourceType: *ResearchStudy*
			 - id: *2*
			 - ...

For more information on the FHIR ResearchStudy and the bundle, visit the FHIR documentation

 - [ResearchStudy](https://www.hl7.org/fhir/researchstudy.html)
 - [Bundle](https://www.hl7.org/fhir/bundle.html)