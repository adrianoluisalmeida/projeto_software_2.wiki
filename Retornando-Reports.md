Retorna todas as solicitações e reportes realizados no aplicativo

**GET**
_localhost:8000/api/reports_ **(Retorna todas)**   
**GET** _localhost:8000/api/reports/{id}_ **(Apenas uma, de acordo com o ID)**   
**GET** _localhost:8000/api/reports/entity/{id}_ **(Todas da entidade correspondente ao ID passado)**    

_Parâmetros de HEADER da requisição_
```js
Accept application/json
Authorization Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImZiY2QzMGZiYWRjNGI5YjRhNzQ0ZTM3ZDc1OWFhZmI1MzRhZGY4NWVkNmY3MjQ1MzVkNWZhM2MwMDFhZDlmMmUyYjY2OTljOTIwMDliMTBiIn0.eyJhdWQiOiIzIiwianRpIjoiZmJjZDMwZmJhZGM0YjliNGE3NDRlMzdkNzU5YWFmYjUzNGFkZjg1ZWQ2ZjcyNDUzNWQ1ZmEzYzAwMWFkOWYyZTJiNjY5OWM5MjAwOWIxMGIiLCJpYXQiOjE1MzU0NjUwMzksIm5iZiI6MTUzNTQ2NTAzOSwiZXhwIjoxNTY3MDAxMDM5LCJzdWIiOiIxIiwic2NvcGVzIjpbIioiXX0.asEnlsOPdYUuYgxr_IyvUKfa-4SSiFYUYAYm7UeBvImkhT-dT4hRHPxsNC6NR0RlJx5SEQVr1r8z-N-y-CEvic9g6N7bl-EeoMLXoCx54JDef7uLL9uS34dVuHMYsmrtQuNBSPMnxktSxJDn3AsU8HmOMyt0mLv7D5l9RjjFXdPR38lW40UAKdYUXlXFShib7hCbW-G9vv-Ah7BBJCw3Mx6a4Ekwebq8Q-BYTUJFESa-MOhlDAX5Rn1IJiHsUU5B1nGYOZVMMfH_9ElCOycsIepTaVCpsGZHwRSaNjJYaTPVjZOsFSJfjO8iYg2vnwjBeK7cVG2Y58Z-FQpzNF3SJlrsgHA2fr0W7_2TGW1Jpzc5fQeV9HNaRrlFg2EMFVyJoHrG6m9kSjdCZY3n4JxSu-Z18bTDZHmy1bcoBCt-v8AWLn_DhnZ5uQ3gcjbRqjM0Y_DKv5MoETucmiIiplIwSA-VBzJxmaJnUqlOmEpOVuh2jonhhBxGYbho_Inoor31FF1G6izujviuOaFQeXhdfOA8kz0epm6SviB6DvdIJpQv2-5rDnM82LnoEYWRYO07ThqnE2ugXxvaBvUOI4rR0taIbCMK5ON75yFoiO8-BHDhj7vVp0bbZZr5QzedMxeKH5ftXffapPKAo0Yx9NczGuDR7dYPifVu_Hi9RR0BmZw
```

(Onde o código atrás do Bearer é o acess_token da requisição anterior)

**Exemplo de retorno**
```json
[
    {
        "id": 1,
        "description": "teste",
        "photo": "",
        "address": "av roraima",
        "lat": null,
        "lng": null,
        "closing_date": null,
        "status": 1,
        "category_id": 1,
        "entity_id": 1,
        "user_id": 1,
        "created_at": "2018-09-20 04:57:15",
        "updated_at": "2018-09-20 04:57:15"
    },
    {
        "id": 2,
        "description": "teste2",
        "photo": "",
        "address": "rst 287",
        "lat": null,
        "lng": null,
        "closing_date": null,
        "status": 1,
        "category_id": 1,
        "entity_id": 1,
        "user_id": 1,
        "created_at": "2018-09-20 05:00:36",
        "updated_at": "2018-09-20 05:00:36"
    },
    {
        "id": 3,
        "description": "teste2",
        "photo": "a7d5f7fe78cf17e8a535c6e6c677e517.png",
        "address": "rst 287",
        "lat": null,
        "lng": null,
        "closing_date": null,
        "status": 1,
        "category_id": 1,
        "entity_id": 1,
        "user_id": 1,
        "created_at": "2018-09-20 05:04:13",
        "updated_at": "2018-09-20 05:04:13"
    }
]
```

***

Exemplo de imagem enviada com o postman 
http://cidadeunida.pipelinelab.com.br/storage/reports/a7d5f7fe78cf17e8a535c6e6c677e517.png