# Documentação Rota atividades_administrativas

## CREATE atividades_administrativas
	POST - localhost:8000/atividades_administrativas/<id_professor>

**Exemplo de request body**
```json
[
	{
		"id_professor": 2,
		"atividade": "Gestão de Recursos",
		"numero_portaria": 681235,
		"ano_portaria": 2019 
	},
	{
		"id_professor": 2,
		"atividade": "Gestão de Pessoas",
		"numero_portaria": 12357,
		"ano_portaria": 2019 
	},
	{
		"id_professor": 2,
		"atividade": "Gestão de Carros",
		"numero_portaria": 918237,
		"ano_portaria": 2019 
	}
]
```

## READ all atividades_administrativas by id_professor
	GET - localhost:8000/atividades_administrativas/<id_professor>

