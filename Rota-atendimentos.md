# Documentação Rota atendimentos

## CREATE atendimentos
	POST - localhost:8000/atendimentos/<id_professor>

**Exemplo de request body**
```json
[
	{
		"id_professor": 2,
		"dia": "Segunda-Feira1",
		"hora_inicio": "19:30:00",
		"hora_fim": "21:30:00"
	},
	{
		"id_professor": 2,
		"dia": "Segunda-Feira2",
		"hora_inicio": "19:30:00",
		"hora_fim": "21:30:00"
	},
	{
		"id_professor": 2,
		"dia": "Segunda-Feira3",
		"hora_inicio": "19:30:00",
		"hora_fim": "21:30:00"
	},
	{
		"id_professor": 2,
		"dia": "Segunda-Feira4",
		"hora_inicio": "19:30:00",
		"hora_fim": "21:30:00"
	},
	{
		"id_professor": 2,
		"dia": "Segunda-Feira5",
		"hora_inicio": "19:30:00",
		"hora_fim": "21:30:00"
	}
]
```

## READ all atendimentos by id_professor
	GET - localhost:8000/atendimentos/<id_professor>

