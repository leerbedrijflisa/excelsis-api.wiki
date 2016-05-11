``` PATCH /assessments/{id}```

Request
-------

Field             | Description									                                | Allowed		| Allowed values
------------------|-----------------------------------------------------------------------------|---------------|-------------------------------------------------------------------
`id`			  | The id of the assessment.				                                    | No	        |
`studentName`     | The number of the student where the assessment belongs to.			        | Yes	        | See object description.
`studentNumber`   | The number of the student where the assessment belongs to.			        | Yes	        | An eight digit number.
`crebo`           | The unique number assigned to the course the exam belongs to.		        | Yes	        | A five digit number.
`cohort`          | The year the students that need to take exam started their course.		    | Yes	        | A year between 1900 and 2099.
`subject`  	      | The name of the subject of the exam.					                    | Yes	        | Text.
`exam`	          | The name of the exam.							                            | Yes	        | Text.
`assessor`        | A list of all the assessors that where present during the assessment. 	    | Yes           | An array containing strings which exist of letters and spaces.
`assessed`	      | The date and time when the assessment was taken.                            | Yes           | UTC time.
`observations`    | An array of observations made by the assessor in order of the exam.         | Yes           | An array containing strings with `seen`, `not seen` or `not rated`.
`ratings`         | An array of ratings of the observations in oder of the exam.                | No            | An array containing string with `excellent`, `pass` or `fail`.
`norm`            | The minimum requirements to score the specific result.                      | No            | For `excellent` result : [ maximum fail results, minimum pass results, minimum excellent results ]. For `pass` result : [ maximum fail results, minumum pass/excellent results ]. For `fail` result : [ minimum fail results, maximum pass/excellent results ].

Subfields cannot be changed and so the masterparent of this subfield must be completely overwritten.

Student
-------

Field             | Description                                 | Allowed       | Allowed values
------------------|---------------------------------------------|---------------|-------------------------
`student.name`    | The number of the student. 			        | Yes	        | Letters and spaces.
`student.number`  | The number of the student. 			        | Yes	        | An eight digit number.


Assessor
--------
Field			| Description
------------------------|------------
`assessor.firstName`	| The first name of the assessor.
`assessor.lastName`	| The last name of the assessor.
`assessor.userName`	| The username of the assessor.
`assessor.teacherCode`	| The teacher code of the assessor.

Example
-------
```JSON
[{
    "action": "replace",
    "field": "observations",
    "value": ["not rated", "not seen", "seen", "not seen"]
}]
```