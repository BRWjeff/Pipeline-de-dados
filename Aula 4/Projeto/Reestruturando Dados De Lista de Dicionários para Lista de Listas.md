**Ref:** [[Pipeline de dados|Reestruturando Dados Lista de Listas]]
### 🧠 **Contexto**
Durante o tratamento final dos dados, decidimos **migrar de uma lista de dicionários para uma lista de listas** — formato mais compatível com CSVs.
### 🧱 **Por que mudar?**
- 🗃️ **Lista de dicionários** → estrutura flexível, útil durante o processamento.
- 📋 **Lista de listas** → estrutura ideal para exportação em CSV (formato tabular).
- ⚠️ Soluciona o problema de campos ausentes, como `"Data da Venda"` nos dados da empresa A.
### 🛠️ **Passo a Passo da Conversão**
#### 1️⃣ **Definir cabeçalho da tabela**
```python
nomes_colunas = list(combined_list[-1].keys())
```
🔍 Acessa as chaves do último registro (que possui todos os campos, incluindo `"Data da Venda"`).
2️⃣ **Criar estrutura da tabela**
```python
dados_combinados_tabela = [nomes_colunas]
```
📌 A primeira linha da tabela conterá os nomes das colunas.
3️⃣ **Preencher os dados com tratamento**
```python
for row in combined_list:
    linha = []
    for coluna in nomes_colunas:
        linha.append(row.get(coluna, 'Indisponivel'))
    dados_combinados_tabela.append(linha)
```
✅ Cada linha:
- Adiciona os valores de forma segura com `.get()`
- Usa `'Indisponivel'` como valor padrão
🔎 **Verificando os dados**
```python
dados_combinados_tabela[0]     # Cabeçalho
dados_combinados_tabela[1]     # Registro do JSON
dados_combinados_tabela[-1]    # Registro do CSV
```
🧾 Resultado:
- Colunas consistentes para todos os registros.
- `"Data da Venda"` = valor real ou `'Indisponivel'`.
### ✅ **Benefícios da transformação**
- 💾 Pronto para exportação em CSV.
- 🧩 Uniformidade dos dados.
- 🚫 Evita valores nulos e erros de chave ausente.
- 📊 Estrutura mais próxima de banco de dados relacional (SQL-like).
