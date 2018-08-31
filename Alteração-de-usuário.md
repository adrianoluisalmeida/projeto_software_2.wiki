## Endpoint de criação de usuários pela API
Esse endpoint **necessita** de autenticação prévia na API.

**PUT** localhost:8000/api/users   
   
**Obs**: Nesse endpoint não é necessário passar o id do usuário, a aplicação vai identificar o usuário autenticado e modificar o seu próprio registro.

```json
{
    "name": "teste3",
    "email": "admin@gmail.com"
}
```

_Parâmetros adicionais, não obrigatórios na alteração:_

```json
{
    ...
    "password": "teste1234",
    "password_confirmation": "teste1234",
    "role": [1,2]
}
```

```json
//Response
true
```