`GET /assessments/`


Response
--------
```JSON
[
  {
    "id": "009cd07b-266b-4c7e-b25b-be2f4110f117",
    "studentName": "Ramon",
    "studentNumber": "6",
    "crebo": 12345,
    "cohort": 2016,
    "examSubject": "Applicatie Ontwikkelaar",
    "examName": "Developing an application",
    "assessors": [
      "Henk",
      "Meep"
    ],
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
    "criteria": null
  },
  {
    "id": "320d3f1a-4e52-4a08-8c80-99030c44ac95",
    "studentName": "murv",
    "studentNumber": "5",
    "crebo": 12345,
    "cohort": 2016,
    "examSubject": "Applicatie Ontwikkelaar",
    "examName": "Developing an application",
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
    "criteria": null
  }
]
```