# Documentação Rota professors

## CREATE professor
	POST - localhost:8000/professors

**Examplo request**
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

## DELETE professor
	DELETE - localhost:8000/professors/<id>