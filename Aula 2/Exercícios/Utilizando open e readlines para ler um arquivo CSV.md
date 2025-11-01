**Ref:** [[Exercícios|Utilizando open e readlines para ler um arquivo CSV]]

Estávamos elaborando um relatório anual sobre o desempenho da nossa empresa, o Bytebank Banco Digital. Para isso, percebemos a necessidade de extrair dados de um arquivo CSV que contém as informações sobre vendas de nossos produtos.

Considerando que a primeira linha é o cabeçalho, qual das opções abaixo possibilita como resultado a impressão da segunda linha do arquivo [dados_empresaB.csv](https://cdn3.gnarususercontent.com.br/3062-pipeline-dados/dados/dados_empresaB.csv)?

**_Resposta correta_**

```
with open('../data_raw/dados_empresaB.csv') as file: print(file.readlines()[1])
```
Este código abre o arquivo CSV, lê todas as linhas e imprime a segunda linha (índice 1) que contém os dados da primeira venda realizada.
