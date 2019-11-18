# Documentação Rota reunioes_formacao_docente

## CREATE reunioes_formacao_docente
	POST - localhost:8000/reunioes_formacao_docente/<id_professor>

**Exemplo de request body**
```json
[
	{
		"id_professor": 2,
		"dia": "Terça-Feira 1",
		"hora_inicio": "19:30:00",
		"hora_fim": "21:30:00"
	},
	{
		"id_professor": 2,
		"dia": "Terça-Feira 2",
		"hora_inicio": "19:30:00",
		"hora_fim": "21:30:00"
	},
	{
		"id_professor": 2,
		"dia": "Terça-Feira 3",
		"hora_inicio": "19:30:00",
		"hora_fim": "21:30:00"
	}
]
```

## READ all reunioes_formacao_docente by id_professor
	GET - localhost:8000/reunioes_formacao_docente/<id_professor>

