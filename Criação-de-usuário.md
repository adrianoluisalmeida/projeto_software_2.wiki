## Endpoint de criação de usuários pela API

_Esse endpoint não necessita de autenticação prévia na API._

**POST ** _localhost:8000/api/users_

```json
{
    "name": "teste",
    "password": "teste123",
    "password_confirmation": "teste123",
    "email": "teste1@gmail.com"
}
```
Opcional:

```json
{
    ...
    "role": [1,2]
}
```
Se role não for setado, o grupo será (user id = 2)

Response 
```json
{"name":"teste","email":"teste1@gmail.com","updated_at":"2018-08-31 12:37:09","created_at":"2018-08-31 12:37:09","id":2}
```