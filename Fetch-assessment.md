``` GET /assessments/{id}```

Reponse
-------

Field 		  | Description
------------------|--------------------------------
`id`	          | The assessment id
`student`         | The student where the assessment belongs to.
`crebo`           | The unique number assigned to the course the exam belongs to.
`cohort`          | The year the students that need to take exam started their course.
`subject`  	  | The name of the subject of the exam.
`exam`	  | The name of the exam.
`assessor`        | A list of all the assessors that where present during the assessment.
`assessed`	  | The date and time when the assessment was taken.
`observations`    | An array of observations made by the assessor in order of the exam.
`norm`            | The minimum requirements to score the specific result.

Student
-------
Field              | Description
-------------------|---------------------------
`student.name`     | The number of the student.
`student.number`   | The number of the student.

Assessor
--------
Field			| Description
------------------------|------------
`assessor.firstName`	| The first name of the assessor.
`assessor.lastName`	| The last name of the assessor.
`assessor.userName`	| The username of the assessor.
`assessor.teacherCode`	| The teacher code of the assessor.


Criterion
--------

Field                       | Description                              | ???        | Allowed values
----------------------------|------------------------------------------|------------|-------------------------------
`criterion.description`      | The description of the criterion.         | Required   | String.
`criterion.details`          | The details of the criterion.             | Required   | String.
`criterion.rating`           | The associated rating to the criterion.   | Required   | "fail", "pass", "excellent".
`criterion.category`         | The associated category of the criterion. | Required   | String.
Example
-------
Result:
```
 {
	"id": "e2b0dc49-95e8-4a4e-ab00-8e73ba6e6a05",
	"student": {
		"name": "Wilco Bakker",
		"number": "99027394"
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
      		"value": "notRated",
      		"remark": "Hij heeft zn best gedaan!",
      		"markings": [ "Code" ],
      		"criterion": {
        		"description": "De kandidaat moet comments hebben toegevoegd als het onduidelijke code is",
        		"details": "Niet toekennen als de kandidaat geen comments bij onduidelijke code geschreven heeft.",
        		"rating": "Pass",
        		"category": "Code review"
		}
	}],
	"norm" : [{
		"excellent" : [ 0, 17, 4 ],
		"pass" : [ 2, 17 ],
		"fail" : [ 3, 18 ]
	}]
 }
```