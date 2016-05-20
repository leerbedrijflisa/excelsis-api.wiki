`POST /token/`

Request
-------
Field      | Description				  | ???	     | Allowed values
-----------|------------------------------|----------|---------------
`Username` | The username to log in with. | Required | string

###Example
```JSON
{
    "userName": "Ramon"
}
```

Response
--------
Field		| Description
----------------|------------
`user` 		| The username that is logged in.
`token`		| The authorization token.
`tokenExpires`	| The time when the token expires.

###Example
```JSON
{
  "user": "John",
  "token": "eyJhbGciOiJodHRwOi8vd3d3LnczLm9yZy8yMDAxLzA0L3htbGRzaWctbW9yZSNyc2Etc2hhMjU2IiwidHlwIjoiSldUIn0.eyJuYmYiOjE0NjM3MzQ5MzQsImV4cCI6MTQ2Mzc0MjEzNCwiaWF0IjoxNDYzNzM0OTM0LCJ1bmlxdWVfbmFtZSI6WyJKb2huIiwiSm9obiJdLCJpc3MiOiJFeGNlbHNpcyIsImF1ZCI6IkV4Y2Vsc2lzIn0.C2UENqFBmHhv_0QjA7bHagQP8ubnMmhZCSX6sAcNkLGTaoYKY44UpJ5HEydyEqfZcb1wLIjQhzt-R5ERu2Glo8iz9txM2h-t8z73t8nN994_orzk2cBmHacWjv5XpFYQHSGJEbwe4ib-kLc2R_LFKmr61lRIwdIQzNMm_zMARJjifEg2WFu2N0xUDDLULJRsYRI8mE2lh6NDkMRMJ2NzvcEFoe1YEOIai8z3bzh-rVzLYKkquNVBxdW7SdEubI3YpsXhc0vIlUJHo7W76D6PZbul8no_7E830qX78fk63dsBSXVfZOXcn7-4iXAFQtaS6E-45CPgiJV6KzqEJ4LOxw",
  "tokenExpires": "2016-05-20T11:02:14.2830521Z"
}
```