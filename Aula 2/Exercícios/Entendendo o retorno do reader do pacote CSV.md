**Ref:** [[Exercícios|Entendendo o retorno do reader do pacote CSV]]

Durante a leitura dos dados, alguns analistas utilizaram a função reader do pacote csv. Porém, o retorno dessa função não correspondeu ao esperado, tornando necessário o uso de um “for” para iterar e, assim, salvar os dados adequadamente em uma lista:
```python
path_csv = '../data_raw/dados_empresaB.csv'

import csv

dados_csv = []
with open(path_csv, 'r') as file:
    spamreader = csv.reader(file, delimiter=',')
    for row in spamreader:
        dados_csv.append(row)
```
Sobre o retorno da função **reader**, que foi armazenado na variável spamreader, é certo afirmar que é do tipo:

**_Resposta correta_**

Do tipo _csv.reader, esse é um tipo especial que vai guardar a leitura dos dados.

Exatamente! Esse é o tipo correto, pois o csv reader faz a leitura, mas não salva em uma estrutura, deixando essa responsabilidade para o usuário.
