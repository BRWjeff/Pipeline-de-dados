**Ref:** [[Pipeline de dados|Nome colunas e rename]]
### 🧱 Refatorando com a Classe `Dados`
#### 📦 Objetivo:
Criar uma classe `Dados` para organizar o pipeline de tratamento de dados, concentrando responsabilidades e simplificando o script.

---
### 🔑 Características da Classe `Dados`
- `self.path`: caminho do arquivo
- `self.tipo_dados`: tipo do arquivo (`csv` ou `json`)
- `self.dados`: os dados carregados
- `self.nome_colunas`: lista com os nomes das colunas (última linha dos dados)
### 🧠 Método `get_columns()`
📍Responsável por extrair os nomes das colunas.
```python
def get_columns(self):
    return list(self.dados[-1].keys())
```
Usado no construtor para preencher o atributo `self.nome_colunas`.
🏗️ Construtor Atualizado (`__init__`)
```python
def __init__(self, path, tipo_dados):
    self.path = path
    self.tipo_dados = tipo_dados 
    self.dados = self.leitura_dados()
    self.nome_colunas = self.get_columns()
```
✍️ Lendo os nomes das colunas no pipeline
```python
dados_empresaA = Dados(path_json, 'json')
print(dados_empresaA.nome_colunas)
```
### 🔁 Etapa Transform — Renomeando Colunas
#### 🧭 Definimos o `key_mapping` no pipeline:
```python
key_mapping = {
    'Nome do Item': 'Nome do Produto',
    'Classificação do Produto': 'Categoria do Produto',
    ...
}
```
❗ **Regra de negócio**: o `key_mapping` não é parte da classe pois deve ser mantido externo, visível e alinhado com o time de Analytics.
🛠️ Método `rename_columns()`
```python
def rename_columns(self, key_mapping):
    new_dados = []

    for old_dict in self.dados:
        dict_temp = {key_mapping[old_key]: value for old_key, value in old_dict.items()}
        new_dados.append(dict_temp)

    self.dados = new_dados
    self.nome_colunas = self.get_columns()
```
📌 Atualiza os dados _e_ o atributo `nome_colunas`.
✅ Testando no script `fusao_mercado_fev.py`
```python
dados_empresaB.rename_columns(key_mapping)
print(dados_empresaB.nome_colunas)
```
📥 Saída esperada:
```python
['Nome do Produto', 'Categoria do Produto', ...]
```
### 🧹 Limpeza Final
🗑️ Remover as funções `get_columns()` e `rename_columns()` do script principal (`fusao_mercado_fev.py`), pois agora são métodos internos da classe `Dados`.
### 🧩 Próximo passo:
Realizar a fusão (união) dos dados da empresa A e B.