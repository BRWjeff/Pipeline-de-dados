**Ref:** [[Exercícios|Salvando uma lista de listas]]

Durante o desenvolvimento de um projeto, recebemos uma estrutura de dados contendo informações sobre os alunos e suas notas:
```python
dados = [
    ["Nome", "Nota 1", "Nota 2", "Média"],  # Cabeçalho
    ["Lucas", 8.5, 7.2, 7.85],              # Dados do aluno Lucas
    ["Mariana", 9.0, 9.5, 9.25],            # Dados da aluna Mariana
    ["Roberto", 7.0, 6.8, 6.9]              # Dados do aluno Roberto
]
```
Essas informações estão organizadas em uma lista de listas. Para facilitar sua consulta e análise, queremos exportar esses dados para um arquivo CSV chamado "alunos.csv". Dentre as opções abaixo, qual é a maneira correta de realizar essa exportação?


**_Resposta correta_**

```python
import csv

csv_file = "alunos.csv"

with open(csv_file, mode='w') as file:
    csv_writer = csv.writer(file)
    csv_writer.writerows(dados)
```
Esta alternativa faz uso apropriado do `csv.writer` e, em seguida, utiliza `writerows` para escrever múltiplas linhas no arquivo CSV. Como os dados estão em formato de lista de listas, essa é a abordagem correta.
