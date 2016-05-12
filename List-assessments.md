`GET /assessments/`


Response
--------
Field 		  | Description
------------------|--------------------------------
`id`              | The assessment id
`student`         | The student where the assessment belongs to.
`crebo`           | The unique number assigned to the course the exam belongs to.
`cohort`          | The year the students that need to take exam started their course.
`subject`  	  | The name of the subject of the exam.
`exam`	          | The name of the exam.
`assessor`        | A list of all the assessors that where present during the assessment.
`assessed`	  | The date and time when the assessment was taken.
`observations`    | An array of observations made by the assessor in order of the exam.
`norm`            | The minimum requirements to score the specific result.
Student
-------
Field              | Description
-------------------|------------
`student.name`     | The name of the student.
`student.number`   | The number of the student.

Assessor
--------
Field			| Description
------------------------|------------
`assessor.firstName`	| The first name of the assessor.
`assessor.lastName`	| The last name of the assessor.
`assessor.userName`	| The username of the assessor.
`assessor.teacherCode`	| The teacher code of the assessor.

### Observation

Field                       | Description
----------------------------|--------------------------------------
`observations.value`        | The value of the observation.
`observations.remark`       | The remark of the observation.
`observations.description`  | The description of the observation.
`observations.criteria`     | The criteria of the observation.

### Criteria

Field                       | Description
----------------------------|-------------------------------------------
`criteria.description`      | The description of the criteria.
`criteria.details`          | The details of the criteria.
`criteria.rating`           | The associated rating to the criteria.
`criteria.category`         | The associated category of the criteria.
Example
-------
Result:
```JSON
[
  {
    "id": "559b31b8-fc45-4f65-848a-6d8c8ad58f33",
    "student": {
        "name": "Ramon Meijers",
        "number": "613547852"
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
    "assessed": "2016-3-29T09:05:00Z",
    "observations": [
      "seen",
      "not seen",
      "seen",
      "not rated"
    ],
    "norm": [
      {
        "excellent": [
          0,
          17,
          4
        ],
        "pass": [
          2,
          17
        ],
        "fail": [
          3,
          18
        ]
      }
    ],
    "criteria": [
      {
        "description": "De kandidaat heeft z'n best gedaan.",
        "details": "Niet toekennen als de kandidaat z'n best niet heeft gedaan!",
        "rating": "pass"
      }
    ]
  },
  {
    "id": "6b1f2bb2-d65a-4c2b-a293-923cbcce24ae",
    "student": {
        "name": "Roald Teunissen",
        "number": "598567865"
    },
    "crebo": 12345,
    "cohort": 2016,
    "subject": "Applicatie Ontwikkelaar",
    "exam": "Developing an application",
    "assessors": [
      "Meneer Ronkes",
      "Meneer Snoek"
    ],
    "assessed": "2016-3-29T09:02:00Z",
    "observations": [
      "seen",
      "not seen",
      "seen",
      "not rated"
    ],
    "norm": [
      {
        "excellent": [
          0,
          17,
          4
        ],
        "pass": [
          2,
          17
        ],
        "fail": [
          3,
          18
        ]
      }
    ],
    "criteria": [
      {
        "description": "De kandidaat heeft z'n best gedaan.",
        "details": "Niet toekennen als de kandidaat z'n best niet heeft gedaan!",
        "rating": "pass"
      }
    ]
  }
]
```