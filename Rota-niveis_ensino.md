# Documentação Rota niveis_ensino

## CREATE niveis_ensino
	POST - localhost:8000/niveis_ensino

**Exemplo de request body**
```json
{
	"nome": "Ensino Médio"
}
```

## READ all niveis_ensino
	GET - localhost:8000/niveis_ensino 

## READ niveis_ensino by id
	GET - localhost:8000/niveis_ensino/<id>

## UPDATE niveis_ensino
	PUT - localhost:8000/niveis_ensino/<id>

**Exemplo de request body**
```json
{
	"nome": "Ensino Superior"
}
```

## DELETE niveis_ensino
	DELETE - localhost:8000/niveis_ensino/<id>