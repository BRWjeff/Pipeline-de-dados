
**Ref:** [[Pipeline de dados|Combinação de Dados Empresa A + B]]
### 🎯 Objetivo
Unificar os dados de duas empresas que se fundiram, criando **um único arquivo** para a equipe de **BI**.
### 📦 **1. Extração e Estrutura dos Dados**

✅ Dados carregados com sucesso no **Jupyter Notebook**:
- Empresa A: arquivo em **JSON**
- Empresa B: arquivo em **CSV**
 📊 Estrutura dos dados:
- **JSON** → Lista de dicionários
- **CSV** → Lista de dicionários (convertido com `DictReader`)
### 🔍 **2. Diferença entre os nomes das colunas**

| Empresa A (JSON)        | Empresa B (CSV)                 |
| ----------------------- | ------------------------------- |
| `Nome do Produto`       | `Nome do Item`                  |
| `Categoria do Produto`  | `Classificação do Produto`      |
| `Preço do Produto (R$)` | `Valor em Reais (R$)`           |
| `Quantidade em Estoque` | `Quantidade em Estoque` (igual) |
| `Filial`                | `Nome da Loja`                  |
| _(ausente)_             | `Data da Venda`                 |
🧠 As colunas têm o **mesmo significado**, mas com **nomenclaturas diferentes**.
### 🛠️ **3. Comparando as colunas**
- Obteve-se as colunas com:
```python
nome_colunas_json = list(dados_json[0].keys())
nome_colunas_csv = list(dados_csv[0].keys())
```
- Quantidade de colunas:
```python
len(nome_colunas_json)  # 5
len(nome_colunas_csv)   # 6
```
- `Data da Venda` é uma coluna **exclusiva da empresa B**.
### 🤝 **4. Alinhamento com a Equipe de BI**
🗣️ É importante consultar a **equipe de analytics/BI** para:
- Confirmar **quais colunas devem ser mantidas**
- Definir os **nomes padronizados**
- Verificar a **importância da coluna extra** (`Data da Venda`)
### ✅ Conclusão
📌 Antes de unir os dados:
- Padronizar nomes de colunas
- Decidir o que fazer com colunas **ausentes em um dos arquivos**
📤 **Próximo passo:**  
Enviar as listas `nome_colunas_json` e `nome_colunas_csv` à equipe de BI → aguardar retorno para aplicar transformações no código.