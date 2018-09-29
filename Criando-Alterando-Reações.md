Criando de reações

**POST** _localhost:8000/api/reports/react/{react_id}_

_Exemplo com campos obrigatórios_
```json
{
    "id": 1,
    "reaction": 1,
    "comment": "teste3333",
    "user_id": 1,
    "report_id": 1
}
```

Alteração de reações

**PUT** _localhost:8000/api/reports/react/{react_id}_

_Exemplo com campos obrigatórios_
```json
{
    "reaction": 1,
    "comment": "teste3333",
    "user_id": 1,
    "report_id": 1
}
```

Response 
```json
true
```