**Ref:** [[Saber Mais|Para saber mais recursos para trabalhar com dicionários Python]]
### 📌 O que é?
Um **dicionário** em Python é uma estrutura de dados **não ordenada** composta por pares **chave: valor**. É **mutável**, permitindo alterações após sua criação.
```python
meu_dicionario = {
    "chave1": "valor1",
    "chave2": "valor2",
    "chave3": "valor3"
}
```
🔑 1. `.keys()` — Obter todas as chaves
Retorna uma visão com todas as chaves do dicionário. Pode ser convertido em lista.
```python
meu_dicionario.keys()  
# ➜ dict_keys(['chave1', 'chave2', 'chave3'])

list(meu_dicionario.keys())
# ➜ ['chave1', 'chave2', 'chave3']
```
🎯 2. `.values()` — Obter todos os valores
Retorna apenas os valores contidos no dicionário.
```python
meu_dicionario.values()
# ➜ dict_values(['valor1', 'valor2', 'valor3'])
```
🧪 3. `.items()` — Obter pares chave-valor
Retorna os itens completos do dicionário como tuplas.
```python
meu_dicionario.items()
# ➜ dict_items([('chave1', 'valor1'), ('chave2', 'valor2')])
```
### 🛠️ Outras funcionalidades úteis

- ✅ Adicionar ou atualizar: `meu_dicionario["nova_chave"] = "novo_valor"`
- ❌ Remover item: `del meu_dicionario["chave"]`
- 🔍 Acessar valor: `meu_dicionario["chave"]`
- 🧼 Limpar tudo: `meu_dicionario.clear()`
### 📚 Quer ir além?
Consulte a [documentação oficial do Python](https://docs.python.org/pt-br/3/tutorial/datastructures.html#dictionaries) para aprofundar seu conhecimento em dicionários.