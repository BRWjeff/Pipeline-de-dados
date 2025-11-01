**Ref:** [[Exercícios|Diagnóstico de problemas no processo de salvamento de dados]]

No desenvolvimento de um projeto, uma etapa crítica do processo não está funcionando corretamente: a etapa de salvar os dados, o que tem gerado desconforto e preocupação em todo o time. O código em questão é o seguinte:
```python
# Salvando dados
transformando_dados_tabela(dados_fusao, nome_colunas_fusao)
path_dados_combinados = 'data_processed/dados_combinados.csv'
salvando_dados(dados_fusao, path_dados_combinados)
print(path_dados_combinados)
```
Ao analisar o código, é importante identificar a possível causa do erro. Considere as opções a seguir e escolha a alternativa que se adequa a essa causa:

**_Resposta correta_**

Não recebemos o retorno da função `transformando_dados_tabela`, que retorna uma lista de listas, a estrutura de dados esperada pela função `salvando_dados`.

Conhecer a assinatura da função e entender seus parâmetros de entrada e saída é fundamental para identificar possíveis problemas.