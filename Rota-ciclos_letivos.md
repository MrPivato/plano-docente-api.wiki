# Documentação Rota ciclos_letivos

## CREATE ciclos_letivos
	POST - localhost:8000/ciclos_letivos

**Exemplo de request body**
```json
{
	"ano": 2019,
	"semestre": 1,
	"nivel_ensino_id": 2
}
```

## READ all ciclos_letivos
	GET - localhost:8000/ciclos_letivos 

## READ ciclos_letivos by id
	GET - localhost:8000/ciclos_letivos/<id>

## UPDATE ciclos_letivos
	PUT - localhost:8000/ciclos_letivos/<id>

**Exemplo de request body**
```json
{
        "*":"*"
}
```
_*Obs: os campos que deseja editar_

## DELETE ciclos_letivos
	DELETE - localhost:8000/ciclos_letivos/<id>