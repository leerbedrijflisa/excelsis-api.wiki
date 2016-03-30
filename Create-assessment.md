```
POST /assessments/
```

Request
--------

### Data fields

Field             | Description
------------------|--------------------------------------------------------------------------------------------------------------------------------------
`studentName`     | The number of the student where the assessment belongs to.										|
`studentNumber`   | The number of the student where the assessment belongs to.										|
`crebo`           | The unique number assigned to the course the exam belongs to.									|
`cohort`          | The year the students that need to take exam started their course.									|
`assessor`        | A list of all the assessors that where present during the assessment. 								|
`assessed`	  | The date and time when the assessment was taken.											|
`observations`    | An array of observations made by the assessor in order of the exam. A single observation can be `seen`, `not seen` or `not rated`.	|

### Example

Request:
```
  {
    "observations" : ["seen", "not seen", "seen", "not rated", "not seen", "not rated"]
  }
```
Result:
```
  {
    "id" : "299d7a63-837e-4635-a48d-edfbe6972c39",
    "observations" : ["seen", "not seen", "seen", "not rated", "not seen", "not rated"]
  }
```