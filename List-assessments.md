`GET /assessments/`


Response
--------
```JSON
[
  {
    "id": "559b31b8-fc45-4f65-848a-6d8c8ad58f33",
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