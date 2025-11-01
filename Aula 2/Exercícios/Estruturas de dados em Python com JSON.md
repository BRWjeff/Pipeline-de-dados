**Ref:** [[Exercícios|Estruturas de dados em Python com JSON]]

Imagine que você está trabalhando como desenvolvedor(a) para a Clínica Médica Voll. Recentemente, a clínica optou por criar um novo arquivo JSON para armazenar a lista de cadastro de pacientes, onde cada paciente é representado como uma entrada neste arquivo. Cada entrada é composta pelo nome, idade, gênero e data da última consulta.

Link do arquivo [pacientes.json](https://cdn3.gnarususercontent.com.br/3062-pipeline-dados/dados/pacientes.json)


```json
[{"nome": "Igor", "idade": 30, "gênero": "M", "data": "18/10/2023"},
{"nome": "Millena", "idade": 22, "gênero": "F", "data": "02/10/2023"},
{"nome": "Cláudia", "idade": 20, "gênero": "F", "data": "10/10/2023"}]
```

Como eles lhe solicitaram escrever um script Python que utilize a biblioteca json para ler esses dados, você escreveu o seguinte código:
```python
import json

with open('pacientes.json', 'r') as file:
  dados_json = json.load(file)

print(type(dados_json))
print(type(dados_json[0]))
```
Considerando este cenário, qual é a saída esperada do código acima ?

**_Resposta correta_**

`<class 'list'>` e `<class 'dict'>`
O código carrega o arquivo `pacientes.json` para a variável `dados_json` e, logo em seguida, imprime o tipo de estrutura em que esses dados estão armazenados. Como o arquivo é uma lista de dicionários, a primeira impressão será `<class 'list'>` e a segunda será `<class 'dict'>`.