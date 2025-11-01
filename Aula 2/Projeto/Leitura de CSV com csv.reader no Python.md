
**Ref:** [[Pipeline de dados|Leitura csv.reader]]
### 📌 Objetivo

Ler os dados da empresa B (formato CSV) representando linhas **e colunas** com clareza, diferente do que obtivemos com `readlines()`.
📥 **1. Importar biblioteca csv**
```cpp
import csv
```
🧰 A biblioteca `csv` é padrão no Python e permite ler arquivos CSV com separação por colunas.
📂 **2. Abrir o arquivo com open() + csv.reader()**
```python
with open(path_csv, 'r') as file:
  print(csv.reader(file, delimiter=','))
```
🧩 `csv.reader()` cria um **objeto iterável**, mas não exibe diretamente os dados.

🔁 **3. Percorrer os dados com for**
```sql
for row in spamreader:
    print(row)
```
🔄 Exibe cada linha do CSV como uma **lista de valores separados** por colunas.

📋 **4. Armazenar os dados em uma lista**
```sql
dados_csv = []
with open(path_csv, 'r') as file:
    spamreader = csv.reader(file, delimiter=',')
    for row in spamreader:
        dados_csv.append(row)
```

📦 Os dados agora estão salvos em uma **lista de listas** (`dados_csv`).
🔍 **5. Explorar a estrutura resultante**
```css
dados_csv[0] 
dados_csv[0][0]
```


📌 Com isso, temos:

- Cada linha do CSV → uma lista
- `dados_csv` → lista de listas (estrutura ideal para leitura por linhas e colunas)
### ⚠️ Observação

A estrutura final de leitura (`lista de listas`) **difere do JSON**, que era uma `lista de dicionários`.  
🔧 Para unificar o tratamento entre JSON e CSV, será necessário fazer uma conversão futura, tornando os registros do CSV em dicionários.