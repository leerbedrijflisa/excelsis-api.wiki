```
POST /assessments/
```

Request
--------

### Data fields

Field             | Description                                                                 | ???           | Allowed values
------------------|-----------------------------------------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
`student`         | The student where the assessment belongs to.                                | Optional      | Letters and spaces.
`crebo`           | The unique number assigned to the course the exam belongs to.		        | Optional      | A five digit number.
`cohort`          | The year the students that need to take exam started their course.		    | Optional      | A year between 1900 and 2099.
`subject`  	      | The name of the subject of the exam.					                    | Required      | Text.
`exam`	          | The name of the exam.							                            | Required      | Text.
`assessor`        | A list of all the assessors that where present during the assessment. 	    | Optional      | An array containing strings which exist of letters and spaces.
`assessed`	      | The date and time when the assessment was taken.				            | Optional      | UTC time.
`observations`    | An array of observations made by the assessor in order of the exam.		    | Optional      | An array containing objects which consist of the field `value` which contains the value belonging to the observation, the field `remark` which contains an optional note belonging to that observation and the field `markings` which is an array containing strings that represent the description of the associated criterion. The possible values for `value` are `seen`, `not seen` and `not rated`.
`norm`            | The minimum requirements to score the specific result.                      | Required      | For `excellent` result : [ maximum fail results, minimum pass results, minimum excellent results ]. For `pass` result : [ maximum fail results, minumum pass/excellent results ]. For `fail` result : [ minimum fail results, maximum pass/excellent results ].

### Student

Field              | Description                  | ???           | Allowed values
-------------------|------------------------------|---------------|------------------------
`student.name`     | The name of the student.     | Optional      | Letters and spaces.
`student.number`   | The number of the student.   | Optional      | An eight digit number.

### Assessor

Field			| Description			   | ???	| Allowed values
------------------------|----------------------------------|------------|-----------------------------
`assessor.firstName`	| The first name of the assessor.  | Required	| Letters and spaces.
`assessor.lastName`	| The last name of the assessor.   | Required	| Letters and spaces.
`assessor.userName`	| The username of the assessor.	   | Required	| Letters, spaces and numbers.
`assessor.teacherCode`	| The teacher code of the assessor.| Required	| Letters.

### Observation

Field                       | Description                          | ???        | Allowed values
----------------------------|--------------------------------------|------------|-------------------------------
`observations.value`        | The value of the observation.        | Optional   | "notRated", "notSeen", "seen".
`observations.remark`       | The remark of the observation.       | Optional   | String.
`observations.markings`     | The markings of the observation.     | Optional   | Array of strings.
`observations.criterion`     | The criterion of the observation.     | Required   | Criterion object. 

### Criterion

Field                       | Description                              | ???        | Allowed values
----------------------------|------------------------------------------|------------|-------------------------------
`criterion.description`      | The description of the criterion.         | Required   | String.
`criterion.details`          | The details of the criterion.             | Required   | String.
`criterion.rating`           | The associated rating to the criterion.   | Required   | "fail", "pass", "excellent".
`criterion.category`         | The associated category of the criterion. | Required   | String.

### Example

Request:
```
 {
	"student": {
		name: "Wilco Bakker",
		Number: 99027394
	},
	"crebo": 12345,
	"cohort": 2016,
	"subject": "Applicatie Ontwikkelaar",
	"exam": "Developing an application",
	"assessors": [{
		"firstName": "Joost",
        	"lastName": "Ronkes Agerbeek",
        	"userName": "raj",
        	"teacherCode": "raj"
        },
        {
		"firstName": "Peter",
            	"lastName": "Snoek",
            	"userName": "snp",
            	"teacherCode": "snp"
        }],
	"assessed": "2016-3-29T09:02:00Z",
	"observations": [{
		"value": "not rated",
		"remark": "Nou hoor.",
		"markings": [ "question" ],
		"criterion" : {
			"description": "De kandidaat heeft z'n best gedaan.",
			"details": "Niet toekennen als de kandidaat z'n best niet heeft gedaan!",
			"rating": "pass",
			"category": "Iteratielog"
		}
	}],
	"norm" : [{
		"excellent" : [ 0, 17, 4 ],
		"pass" : [ 2, 17 ],
		"fail" : [ 3, 18 ]
	}]
 }
```
Result:
```
 {
	"id": "e2b0dc49-95e8-4a4e-ab00-8e73ba6e6a05",
	"student": {
		name: "Wilco Bakker",
		Number: 99027394
	},
	"crebo": 12345,
	"cohort": 2016,
	"subject": "Applicatie Ontwikkelaar",
	"exam": "Developing an application",
	"assessors": [{
		"firstName": "Joost",
        	"lastName": "Ronkes Agerbeek",
        	"userName": "raj",
        	"teacherCode": "raj"
        },
        {
		"firstName": "Peter",
            	"lastName": "Snoek",
            	"userName": "snp",
            	"teacherCode": "snp"
        }],
	"assessed": "2016-3-29T09:02:00Z",
	"observations": [{
		"value": "not rated",
		"remark": "Nou hoor.",
		"markings": [ "question" ],
		"criterion" : {
			"description": "De kandidaat heeft z'n best gedaan.",
			"details": "Niet toekennen als de kandidaat z'n best niet heeft gedaan!",
			"rating": "pass",
			"category": "Iteratielog"
		}
	}],
	"norm" : [{
		"excellent" : [ 0, 17, 4 ],
		"pass" : [ 2, 17 ],
		"fail" : [ 3, 18 ]
	}]
 }
```