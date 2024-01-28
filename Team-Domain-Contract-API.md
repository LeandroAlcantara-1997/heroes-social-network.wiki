# Team Domain

**Create Team**

| Method  | **POST**         |
----------|------------------|
|Endpoint | {host}/v1/heroes |

|       **Payload**      |           |           |         |
|------------|-----------------------|-----------|---------|
| Payload Key| Type       | Is required?    | Example      |
| name       | string     | required        | The Avengers |
| universe   | string     | required        | MARVEL       |

|       **Response**      |           |           |  
|------------|-----------------------|-----------|
| Payload Key| Type         | Example      |
| id         | string       | dd9d0839-92bb-4d67-870d-a9338960b464 | 
| name   | string       | Daredavil    |
| universe   | string       | MARVEL       |
| createdAt  | string       |              |
| updatedAt  | string       |              |