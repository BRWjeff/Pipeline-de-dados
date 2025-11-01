**Ref:** [[Exercícios|Salvando CSV a partir de uma lista de dicionários]]

Como gerente de uma loja, você mantém uma lista chamada “lista_clientes” que contém informações armazenadas de sua clientela. Essa lista desempenha um papel significativo no funcionamento eficaz do seu negócio, facilitando tanto o atendimento personalizado quanto a administração da loja.

Como cada cliente é representado por um dicionário contendo detalhes específicos, considere a lista `lista_clientes`.
```python
lista_clientes = [
    {
        "Nome": "Lucas Silva",
        "Idade": 28,
        "E-mail": "lucas.silva@email.com"
    },
    {
        "Nome": "Mariana Oliveira",
        "Idade": 34,
        "E-mail": "mariana.oliveira@email.com"
    },
    {
        "Nome": "Roberto Alves",
        "Idade": 42,
        "E-mail": "roberto.alves@email.com"
    }
]
```
No objetivo de registrar essas informações em um arquivo csv chamado "clientes.csv", quais das **duas opções** abaixo apresentam códigos corretos para realizar essa ação?

**_resposta correta_**
```python
import csv

fieldnames = list(lista_clientes[1].keys())

csv_file = "clientes.csv"

with open(csv_file, mode='w', newline='') as file:
    
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(lista_clientes)
```
Muito bem! Utilizando o método `writer.writerows`, o código está preparado para escrever uma lista de dicionários no arquivo CSV. Além disso, ele inclui um cabeçalho para contextualizar os dados.
```python
import csv

fieldnames = list(lista_clientes[1].keys())

csv_file = "clientes.csv"

with open(csv_file, mode='w', newline='') as file:
    writer = csv.DictWriter(file, fieldnames=fieldnames)

    writer.writeheader()
    for row in lista_clientes:
        writer.writerow(row)
```
Excelente! O código emprega uma combinação do cabeçalho e um loop `for` para escrever cada dicionário individualmente no arquivo CSV, assegurando que os dados sejam registrados de forma organizada.