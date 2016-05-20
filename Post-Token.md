`POST /token/`

Request
-------
Field      | Description				  | ???	     | Allowed values
-----------|------------------------------|----------|---------------
`Username` | The username to log in with. | Required | string

###Example
```JSON
{
    "userName": "Bill"
}
```

Response
--------
Field     	   | Description											   | ???	  | Allowed values
---------------|-----------------------------------------------------------|----------|---------------
`user` 		   | The username to log in with                               | Required | text
`token` 	   | The JWT. [More information](http://jwt.io/introduction/). | Required | text
`tokenExpires` | The username to log in with                               | Required | text

###Example
```JSON
{
  "user": "bill",
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6bnVsbH0.
            eyJ1bmlxdWVfbmFtZSI6WyJiaWxsIiwiQmlsbCBHYXRlcyJdLCJpc3MiOiJCcmVha3BvaW50IiwiYXVkIjoiQnJlYWtwb2ludCIsImV4cCI6MTQ0OTQ4NDg1N30.
            eI2Jm5BXKqahjMCTo3hzu2KLFN6JTgAfVDdJelWDdiZE783DRr22fu-z3C37fYxuWfuonl71Dn_7KaYIoujwMsE1xUs34AZTngk08PtgrCiHgXVIi2X9zUmxXPqaYEz7TiQNWpv-ncUal9lukCqH2g94ac7ZmORlQfkDzqVT6fs7lPZPjrVf_yrD-y4e0SmyBrwP5wB8kfMwMzKZjJX0vH8_ZBiga3Pwzxdt6jg_9_ZgO0czSgcFSP15nqTKA2tGyjeDpbXjVH995MVnEg3ZNKZ33NcpgeiyhUx8l-h4FBXB9LvniJrXAkIWEHwLnAN6FvzqYZ0UE4nDMG_YzZNycw",
  "tokenExpires": "2015-12-07T10:40:57.7744369Z"
}
```