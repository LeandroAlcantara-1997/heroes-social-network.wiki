
## Hero API

**Create Hero**

| Method  | **POST**         |
----------|------------------|
|Endpoint | {host}/v1/heroes |

|       **Payload**      |           |           |         |
|------------|-----------------------|-----------|---------|
| Payload Key| Type       | is required?    | Example      |
| heroName   | string     | required        | Daredavil    |
| civilName  | string     | required        | Matt Murdock |
| hero       | boolean    | optional        | true         |
| universe   | string     | required        | MARVEL       |

|       **Response**      |           |           |  
|------------|-----------------------|-----------|
| Payload Key| Type         | Example      |
| id         | string       | dd9d0839-92bb-4d67-870d-a9338960b464 | 
| heroName   | string       | Daredavil    |
| civilName  | string       | Matt Murdock |
| hero       | boolean      | true         |
| universe   | string       | MARVEL       |


**Update Hero**

| Method  | **PUT**         |
----------|------------------|
|Endpoint | {host}/v1/heroes?id=dd9d0839-92bb-4d67-870d-a9338960b464 |

|       **Payload**      |           |           |         |
|------------|-----------------------|-----------|---------|
| Payload Key| Type       | is required?    | Example      |
| heroName   | string     | required        | Daredavil    |
| civilName  | string     | required        | Matt Murdock |
| hero       | boolean    | optional        | true         |
| universe   | string     | required        | MARVEL       |

|       **Response**      |           |           |  
|------------|-----------------------|-----------|
| Payload Key| Type         | Example      |
| id         | string       | dd9d0839-92bb-4d67-870d-a9338960b464 | 
| heroName   | string       | Daredavil    |
| civilName  | string       | Matt Murdock |
| hero       | boolean      | true         |
| universe   | string       | MARVEL       |


**Get Hero**

| Method  | **PUT**         |
----------|------------------|
|Endpoint | {host}/v1/heroes?id=dd9d0839-92bb-4d67-870d-a9338960b464 |

|       **Response**      |           |           |  
|------------|-----------------------|-----------|
| Payload Key| Type         | Example      |
| id         | string       | dd9d0839-92bb-4d67-870d-a9338960b464 | 
| heroName   | string       | Daredavil    |
| civilName  | string       | Matt Murdock |
| hero       | boolean      | true         |
| universe   | string       | MARVEL       |


