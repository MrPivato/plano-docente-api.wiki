# Documentação Rota atividades_extensao

## CREATE atividades_extensao
	POST - localhost:8000/atividades_extensao/<id_professor>

**Exemplo de request body**
```json
[
	{
		"id_professor": 2,
		"titulo": "Bolsa de Extensão 1",
		"numero_edital": 469812,
		"ano_edital": 2019
	},
	{
		"id_professor": 2,
		"titulo": "Bolsa de Extensão 2",
		"numero_edital": 8908,
		"ano_edital": 2019
	},
	{
		"id_professor": 2,
		"titulo": "Bolsa de Extensão 3",
		"numero_edital": 132132,
		"ano_edital": 2019
	}
]
```

## READ all atividades_extensao by id_professor
	GET - localhost:8000/atividades_extensao/<id_professor>

