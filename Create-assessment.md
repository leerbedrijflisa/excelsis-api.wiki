```
POST /assessments/
```

Request
--------

### Data fields

Field             | Description
------------------|------------
`Observations`    | An `array` of observations made by the `assessor` in specified order. A single observation can be `seen`, `not seen` or `not rated`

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