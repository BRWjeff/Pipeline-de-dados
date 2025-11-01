
**Ref:** [[Pipeline de dados|Renomeando os campos]]
### 🎯 Objetivo
Unificar os dados de duas empresas (JSON + CSV) após fusão, utilizando os **nomes das colunas da empresa A (JSON)** como padrão, conforme definido pelo time de analytics.
### 📝 Situação Atual
- ✅ **JSON**: Estrutura com nomes de colunas corretos → não precisa de ajustes.
- ⚠️ **CSV**: Nomes diferentes → precisam ser renomeados para padronização.
### 🗂️ Estratégia
1. 🔁 **Passar por cada registro do CSV**
2. 🔑 **Criar dicionário de mapeamento de nomes** (`key_mapping`)
3. 🧱 **Construir nova lista de registros com os nomes padronizados**

🧩 Estrutura do `key_mapping`
```python
key_mapping = {
    'Nome do Item': 'Nome do Produto',
    'Classificação do Produto': 'Categoria do Produto',
    'Valor em Reais (R$)': 'Preço do Produto (R$)',
    'Quantidade em Estoque': 'Quantidade em Estoque',
    'Nome da Loja': 'Filial',
    'Data da Venda': 'Data da Venda'
}
```

🔨 Código de transformação
```python
new_dados_csv = []

for old_dict in dados_csv:
    dict_temp = {}
    for old_key, value in old_dict.items():
        dict_temp[key_mapping[old_key]] = value
    new_dados_csv.append(dict_temp)
```
🔍 Validação
```python
new_dados_csv[0]
```
💡 **Resultado esperado**:
```python
{'Nome do Produto': 'Lápis de sobrancelha',
 'Categoria do Produto': 'Roupas',
 'Preço do Produto (R$)': '55.17',
 'Quantidade em Estoque': '62',
 'Filial': 'Filial 1',
 'Data da Venda': '2023-04-13 18:58:06.794203'}
```
### ✅ Conclusão
- Nomes dos campos estão padronizados.
- CSV e JSON agora compartilham **estrutura idêntica** (lista de dicionários).
- 💡 **Próximo passo**: **Unir os dois conjuntos de dados** numa única lista para entrega ao cliente.