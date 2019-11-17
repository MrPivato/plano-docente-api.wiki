# Documentação Rota projetos_ensino

## CREATE projetos_ensino
	POST - localhost:8000/projetos_ensino/<id_professor>

**Exemplo de request body**
```json
[
	{
		"id_professor": 2,
		"titulo": "Projeto 1",
		"numero_edital": 7351,
		"ano_edital": 2019
	},
	{
		"id_professor": 2,
		"titulo": "Projeto 2",
		"numero_edital": 9353,
		"ano_edital": 2019
	},
	{
		"id_professor": 2,
		"titulo": "Projeto 3",
		"numero_edital": 3281,
		"ano_edital": 2019
	}
]
```

## READ all projetos_ensino by id_professor
	GET - localhost:8000/projetos_ensino/<id_professor>

