Iteratie 2
===========

* `exam.subject` and `exam.name` will not be an object but will be two separate fields instead being named `examSubject` and `examName`, the same goes for `student.name` and `student.number`, they will be named `studentName` and `studentNumber`. This is an temporarily solution for the fact that `Lisa.Common` lacks the feature of giving the key of an object as validation field.
* The norm is hardcoded for now because we need a parser which has yet to be developed, until then this is the temporary solution we use.