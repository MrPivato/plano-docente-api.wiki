# Documentação Rota cursos

## CREATE cursos
	POST - localhost:8000/cursos

**Exemplo de request body**
```json
{
	"nome": "Informática 1",
	"nivel_ensino_id": 2
}
```

## READ all cursos
	GET - localhost:8000/cursos 

## READ cursos by id
	GET - localhost:8000/cursos/<id>

## UPDATE cursos
	PUT - localhost:8000/cursos/<id>

**Exemplo de request body**
```json
{
        "*":"*"
}
```
_*Obs: os campos que deseja editar_

## DELETE cursos
	DELETE - localhost:8000/cursos/<id>