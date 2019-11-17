# Documentação Rota atividades_pesquisa

## CREATE atividades_pesquisa
	POST - localhost:8000/atividades_pesquisa/<id_professor>

**Exemplo de request body**
```json
[
	{
		"id_professor": 2,
		"titulo": "Bolsa de Pesquisa 1",
		"numero_edital": 63924,
		"ano_edital": 2019
	},
	{
		"id_professor": 2,
		"titulo": "Bolsa de Pesquisa 2",
		"numero_edital": 92531,
		"ano_edital": 2019
	},
	{
		"id_professor": 2,
		"titulo": "Bolsa de Pesquisa 3",
		"numero_edital": 3241,
		"ano_edital": 2019
	}
]
```

## READ all atividades_pesquisa by id_professor
	GET - localhost:8000/atividades_pesquisa/<id_professor>

