
Hero API

**Create Hero**

| Method  | **POST**         |
----------|------------------|
|Endpoint | {host}/v1/heroes |

Payload
`{               
    "heroName": "Daredevil",
    "civilName": "Mateo Murdok",
    "hero":  true,
    "universe": "MARVEL"
}`


| **Code**   | **Description**       | **Status Code** | 
|------------|-----------------------|-----------------|
| error.0001 | Internal Server Error | 500             |
| error.0002 | Invalid field         | 400             |
| error.0003 | Hero not found        | 404             |
| error.0004 | Team not found        | 404             |
| error.0005 | Invalid request       | 400             |
| error.0006 | Team already exists   | 400             |
| error.0007 | Hero already exists   | 400             |
| error.0008 | Game not found        | 404             |
