**Ref:** [[Exercícios|Selecionando valores em um dicionário]]

Dado o dicionário `produto`, que detalha características específicas de um item:
```python
produto = {
    "Nome": "Notebook Gamer",
    "Marca": "TechPower",
    "Preço": 4500.00,
    "Em Estoque": True
}
```
Suponha que estamos trabalhando em um projeto, onde precisamos efetuar várias seleções com base em dicionários semelhantes a este. Considerando essa estrutura, quais das seleções listadas abaixo seriam realizadas sem causar erros?

**_resposta correta_**

```python
produto.get("Descrição", "Não disponível")
```
Isso mesmo! Essa seleção é válida. O método `get()` tentará buscar a chave "Descrição". Como ela não existe no dicionário, o método retornará o valor padrão fornecido, que é "Não disponível".
```python
produto["Preço"]
```
Excelente! A seleção está correta, pois busca diretamente o valor associado à chave "Preço" no dicionário, e essa chave existe na estrutura.
