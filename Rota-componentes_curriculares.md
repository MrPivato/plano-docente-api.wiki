# Documentação Rota componentes_curriculares

## CREATE componentes_curriculares
	POST - localhost:8000/componentes_curriculares

**Exemplo de request body**
```json
{
	"nome": "Prog. Web 1",
	"curso_id": 1,
	"ch_semanal": 10.3
}
```

## READ all componentes_curriculares
	GET - localhost:8000/componentes_curriculares 

## READ componentes_curriculares by id
	GET - localhost:8000/componentes_curriculares/<id>

## UPDATE componentes_curriculares
	PUT - localhost:8000/componentes_curriculares/<id>

**Exemplo de request body**
```json
{
	"nome": "Prog. Web 2",
	"curso_id": 1,
	"ch_semanal": 10.3
}
```
_*Obs: os campos que deseja editar_

## DELETE componentes_curriculares
	DELETE - localhost:8000/componentes_curriculares/<id>