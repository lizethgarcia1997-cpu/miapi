# Documentacion API Users
Este api permite una administracion basica de usuarios que se almacenan en memoria usando la tecnologia de Python y Flask.

### Metodos soportados
- **GET**
- **POST**

### Ruta princial API
- **/v1/users**

### GET
>Este metodo te entrega todos los usuarios que estan en memoria 
- **endpoint**: /v1/users
- **Http Codes Response:**
    - 200 OK
    - 500 internal server error

- **JSON Schema Response:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Schema Body API",
  "type": "object",
  "items": {
    "type": "object",
    "properties": {
      "age": {
        "type": "number"
      },
      "name": {
        "type": "string"
      }
    },
    "required": [
      "age",
      "name"
    ]
  }
```

- **Example Body**

```json
{
    "age": 28,
    "name": "Lizeth"
}
```