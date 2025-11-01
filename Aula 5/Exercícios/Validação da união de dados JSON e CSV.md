**Ref:** [[Exercícios|Validação da união de dados JSON e CSV]]

Você está trabalhando em um pipeline de dados que envolve a união de duas fontes de dados, cada uma representada como uma lista de dicionários. A etapa de união já foi implementada, e agora você precisa criar verificações para garantir que a união tenha ocorrido corretamente.

As duas fontes de dados são dados_json e dados_csv. A união dos dados é armazenada em combined_list, que também é uma lista de dicionários, como se pode observar no código abaixo:.
```ini
combined_list = join(dados_json, dados_csv)
```
Selecione a alternativa correta para a validação da união dos dados.


**_Resposta Correta_**

Verificar o nome das colunas e o total de linhas no final.

```python
# Verificar nomes de colunas
if get_colunas(combined_list) == get_colunas(dados_csv):
    print("Os nomes das colunas estão corretos.")

# Verificar total de linhas
if size_data(combined_list) == size_data(dados_json) + size_data(dados_csv):
    print("O total de linhas está correto.")
```
Exatamente! Esta alternativa confirma se as colunas no conjunto de dados resultante têm os nomes esperados e verifica se o total de linhas no conjunto de dados final corresponde à soma dos totais de linhas nos dados originais.
