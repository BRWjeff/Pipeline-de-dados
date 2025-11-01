**Ref:** [[Pipeline de dados|Renomeio de colunas]]
### 🧠 Refatoração da Leitura de Dados
- Refatoramos a **etapa de extração (leitura)** dos dados.
- Comentário adicionado no código: `// Iniciando a leitura`
- Objetivo: tornar o pipeline mais **entendível para outras pessoas** que acessarem o projeto.
### 🔄 Transformação de Dados

- Adicionado comentário: `// Transformação dos dados`
    
- Etapa de transformação envolveu:
    
    - Identificação de **diferenças nos nomes de colunas** entre empresa A e B.
        
    - Criação da função `get_columns(dados)` para extrair os nomes das colunas:

```python
def get_columns(dados):
    return list(dados[0].keys())
```
🧪 Testes com `get_columns`
```python
dados_json = leitura_dados(path_json, 'json')
nome_colunas_json = get_columns(dados_json)
print(f"Nome colunas dados JSON: {nome_colunas_json}")

dados_csv = leitura_dados(path_csv, 'csv')
nome_colunas_csv = get_columns(dados_csv)
print(f"Nome colunas dados CSV: {nome_colunas_csv}")
```
🧩 Padronização dos Nomes de Colunas
Criado o dicionário `key_mapping` com correspondência dos nomes:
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
🛠️ Criação da Função `rename_columns`
```python
def rename_columns(dados, key_mapping):
    new_dados_csv = []
    for old_dict in dados:
        dict_temp = {}
        for old_key, value in old_dict.items():
            dict_temp[key_mapping[old_key]] = value
        new_dados_csv.append(dict_temp)
    return new_dados_csv
```
Utilização:
```python
dados_csv = rename_columns(dados_csv, key_mapping)
```
### 👁️ Impressão mais clara com f-strings
- Melhorias nos `print()` para facilitar o entendimento:
```python
print(f"Nome colunas dados JSON: {nome_colunas_json}")
print(f"Nome colunas dados CSV: {nome_colunas_csv}")
```
### ✅ Conclusão da Transformação
- Etapa de transformação de colunas concluída com sucesso.
- Próxima etapa será a **unificação dos dados das empresas A e B**.