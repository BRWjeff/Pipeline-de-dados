**Ref:** [[Pipeline de dados|Transformando e salvando dados]]
### 💾 **Etapa: Salvamento de Dados**
---
#### 🗃️ **Problema Inicial**
- A coluna **"Data da Venda"** estava ausente no arquivo final.
- Isso ocorreu porque a função `get_columns()` pegava as **chaves do primeiro registro** (JSON, que não tem a coluna), e não do CSV.
---
#### 🛠️ **Correções e Melhorias**

🔄 **1. Corrigindo `get_columns()`**  
Substituir `dados[0]` por `dados[-1]`:
```python
def get_columns(dados):
    return list(dados[-1].keys())
```
🧩 **2. Padronizando dados para salvar**  
Como listas de dicionários são difíceis de salvar diretamente com `csv.writer`, criamos a função:
```python
def transformando_dados_tabela(dados, nomes_colunas):
    dados_combinados_tabela = [nomes_colunas]
    for row in dados:
        linha = []
        for coluna in nomes_colunas:
            linha.append(row.get(coluna, 'Indisponivel'))
        dados_combinados_tabela.append(linha)
    return dados_combinados_tabela
```
📝 **Objetivo**: Transformar lista de dicionários em **lista de listas** para salvar corretamente no formato CSV.
💽 **3. Salvando com `csv.writer()`**
Criamos a função:
```python
def salvando_dados(dados, path):
    with open(path, 'w') as file:
        writer = csv.writer(file)
        writer.writerows(dados)
```
🔧 **Uso no script**:
```python
dados_fusao_tabela = transformando_dados_tabela(dados_fusao, nome_colunas_fusao)
path_dados_combinados = 'data_processed/dados_combinados.csv'
salvando_dados(dados_fusao_tabela, path_dados_combinados)
print(path_dados_combinados)
```
📄 **Resultado**
- Arquivo CSV gerado com todas as colunas, inclusive **"Data da Venda"**.
- Dados sem essa informação recebem o valor **"Indisponível"**.
- Estrutura clara e pronta para ser consumida por ferramentas externas.
### ✅ **Conclusão**
- Script agora tem **117 linhas** bem organizadas.
- Pipeline dividido em funções reutilizáveis: leitura, transformação, fusão e salvamento.
- Muito mais enxuto e reutilizável do que o notebook original.
### 🚀 **Próximos Passos**
- Refatorar para **orientação a objetos**.
- Reduzir a responsabilidade da pessoa usuária: encapsular lógica e evitar múltiplas variáveis manuais.
- Facilitar reutilização do pipeline com mínima intervenção.
