
**Ref:** [[Pipeline de dados|Salvando os Dados CSV]]
### 🎯 Objetivo
Salvar a lista combinada de registros (`combined_list`) em um arquivo `.csv` para disponibilizar ao time de analytics.
📍 Definindo o Caminho de Salvamento
```python
path_dados_combinados = '../data_processed/dados_combinados.csv'
```
📁 Arquivo será salvo na pasta `data_processed`, com o nome `dados_combinados.csv`.
### 🛠️ Preparando a Escrita com DictWriter
- Usaremos `csv.DictWriter` para salvar a estrutura de **lista de dicionários** em CSV.
- Precisamos definir os nomes das colunas:
```python
nomes_colunas = list(combined_list[0].keys())
```
✍️ Escrevendo o Arquivo CSV
```python
with open(path_dados_combinados, 'w') as file:
    writer = csv.DictWriter(file, fieldnames=nomes_colunas)
    writer.writeheader()

    for row in combined_list:
        writer.writerow(row)
```
✅ O código:
- Cria um escritor de CSV com os **nomes das colunas**.
- Escreve o cabeçalho (`writeheader()`).
- Percorre e escreve cada registro (`writerow(row)`).
⚠️ Erro Encontrado
❗ **Erro**:
```python
ValueError: dict contains fields not in fieldnames: 'Data da Venda'
```
📌 **Causa**:
- O campo `"Data da Venda"` está presente apenas nos dados da empresa B (CSV).
- Ao extrair os nomes das colunas com `combined_list[0]`, usamos um dado do JSON (empresa A), que **não contém esse campo**.
- Isso causou falha ao escrever os registros da empresa B, que possuem esse campo extra.
### 🤔 Reflexão & Ações

💬 O time de BI **precisa decidir** como lidar com esse campo:

- ✅ Incluir o campo e **preencher com valor nulo** (`None` ou `""`) nos dados da empresa A.
- ❌ Remover a coluna `"Data da Venda"` por completo.
- 📞 Solicitar os dados da empresa A **com essa informação**.
📌 Isso reforça a importância de **alinhamento com o time de destino dos dados** antes de finalizar o processamento.
### 📌 Conclusão
- A tentativa de salvar o CSV revelou um ponto importante de inconsistência.
- Agora, é hora de voltar ao time de BI e definir o que fazer com a coluna `"Data da Venda"` antes de salvar definitivamente o arquivo.