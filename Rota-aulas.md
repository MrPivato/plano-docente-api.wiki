# Documentação Rota aulas

## CREATE aulas
	POST - localhost:8000/aulas/<id_professor>

**Exemplo de request body**
```json
[
	{
		"id_professor": 2,
		"curso_id": 2,
		"componente_curricular_id": 1
	},
		{
		"id_professor": 5,
		"curso_id": 3,
		"componente_curricular_id": 2
	},
		{
		"id_professor": 8,
		"curso_id": 4,
		"componente_curricular_id": 3
	}
]
```

## READ all aulas by id_professor (apenas curso e componente curricular)
	GET - localhost:8000/aulas/<id_professor>/cc


## READ all aulas by id_professor (join curso e componente curricular)
	GET - localhost:8000/aulas/<id_professor>/full

