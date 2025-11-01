
**Ref:** [[Pipeline de dados|Unificação JSON & CSV]]
### 🎯 Objetivo

Padronizar os dados de arquivos JSON e CSV em uma **única estrutura** para facilitar manipulações, análises e reaproveitamento de funções.

📊 **1. Estruturas iniciais após leitura**
**JSON:** `lista de dicionários` ✅
Exemplo:
```css
dados_json[0] # {'Nome do Produto': 'Blush em pó', ...}
dados_json[0]['Quantidade em Estoque']  # 7
```
**CSV:** `lista de listas` ⚠️
```css
dados_csv[1][3]  # '62' (Quantidade em Estoque)
```
📌 **Problema**: Manipulações como filtragem, agregações ou transformações por coluna se tornam mais complexas no CSV.
### 🧠 **2. Por que unificar as estruturas?**
- Funções reutilizáveis
- Exploração intuitiva dos dados
- Menos código específico por tipo de arquivo
🔍 Comparação:

|Ação|JSON (lista de dicts)|CSV (lista de listas)|
|---|---|---|
|Acesso por nome de coluna|✅ Fácil|❌ Precisa lembrar o índice|
|Leitura humana|✅ Intuitiva|❌ Confusa|
|Reaproveitamento de funções|✅ Simples|❌ Limitado|
### 🔁 **3. Solução: usar `csv.DictReader()`**

📘 A biblioteca `csv` possui o método **`DictReader`**, que converte o CSV em **lista de dicionários**.
```python
import csv

dados_csv = []
with open(path_csv, 'r') as file:
    spamreader = csv.DictReader(file, delimiter=',')
    for row in spamreader:
        dados_csv.append(row)
```
📌 Resultado:
```python
dados_csv[0]
# {'Nome do Item': 'Lápis de sobrancelha', 'Classificação do Produto': 'Roupas', ...}
```
### ✅ **4. Benefício final**

Agora temos **JSON e CSV** com a **mesma estrutura: `lista de dicionários`** 🧱  
Isso nos permite criar funções genéricas e construir nosso pipeline com maior eficiência.

### 🚀 Conclusão

- 📌 **Padronizar a estrutura para `lista de dicionários` facilita a manipulação de dados.**
- 🛠️ `csv.DictReader` é a chave para essa padronização ao lidar com CSVs.
- 📈 Pronto para seguir com análise, transformação e junção dos dados.