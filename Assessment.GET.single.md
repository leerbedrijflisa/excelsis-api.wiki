Assessments GET Single
======================
``` GET /assessments/{id}```

Reponse
-------

Field 		| Description
------------|--------------------------------
Id		    | The assessment id
Observation | The awnsers to the observations

Example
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