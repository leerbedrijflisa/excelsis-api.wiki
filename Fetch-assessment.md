``` GET /assessments/{id}```

Reponse
-------

Field 		  | Description
------------------|--------------------------------
`id`			  | The assessment id
`studentName`     | The number of the student where the assessment belongs to.
`studentNumber`   | The number of the student where the assessment belongs to.
`crebo`           | The unique number assigned to the course the exam belongs to.
`cohort`          | The year the students that need to take exam started their course.
`examSubject`  	  | The name of the subject of the exam.
`examName`	  | The name of the exam.
`assessor`        | A list of all the assessors that where present during the assessment.
`assessed`	  | The date and time when the assessment was taken.
`observations`    | An array of observations made by the assessor in order of the exam.
`ratings` 	  | An array of ratings of the observations.
`norm`            | The minimum requirements to score the specific result.
##Example
-------
```JSON
{
  "id": "cb76ec97-1356-4288-882b-672f66af101b",
  "observations": [
    "seen",
    "not seen",
    "not rated",
    "seen"
  ]
}
```