Welcome to the vacentral-library wiki!

# Field Mappings

What the fields map to for the REST API when adding PIREPs

| field name | maps to  | description |
|---|---|---|
| pirep id  | id |
| user id | uid | usually their email
| originICAO | f | origin
| destICAO | d | destination
| flightTime | ft | integer, in minutes

```json
{
  "id": "pirepid",
  "uid": "user@email.com",
  "f": "KJFK",
  "d": "KBOS",
  "ft": 130
}
```