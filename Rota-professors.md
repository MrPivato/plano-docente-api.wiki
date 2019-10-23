# Documentação Rota professors

## CREATE professor
	POST - localhost:8000/professors

**Exemplo de request body**
```json
{
	"user_id": 2,
	"nome": "Dener",
	"sexo": "Masculino",
	"email": "denerf@gmail.com",
	"area_conhecimento": "Matemática",
	"categoria": "Professor",
	"regime_trabalho": "Prolongado"
}
```

## READ all professors
	GET - localhost:8000/professors 

## READ professor by id
	GET - localhost:8000/professors/<id>

## UPDATE professor
	PUT - localhost:8000/professors/<id>

**Exemplo de request body**
```json
{
	"user_id": 2,
        "*":"*"
}
```
_*Obs: os campos que deseja editar_

## DELETE professor
	DELETE - localhost:8000/professors/<id>