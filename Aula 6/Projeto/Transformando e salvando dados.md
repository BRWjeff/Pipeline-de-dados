**Ref:** [[Pipeline de dados|Transformando e salvando dados]]
## ✅ **[LOAD] Inserindo a última etapa do Pipeline na Classe `Dados`**
---
### 🧩 Transformando dados para salvar
- A função `transformando_dados_tabela()` foi incorporada como **método da classe `Dados`**.
- Transforma dados de uma **lista de dicionários** para uma **lista de listas**, preservando colunas e preenchendo dados faltantes com `"Indisponível"`.
- Usamos os atributos `self.dados` e `self.nome_colunas` para evitar passagem de parâmetros.
```python
def transformando_dados_tabela(self):
    ...
```
### 💾 Salvando os dados
- Criamos o método `salvando_dados(path)` dentro da classe.
- Internamente, chama `self.transformando_dados_tabela()` para obter a estrutura correta antes de salvar com `csv.writer`.
- Apenas esse método precisa acessar o método anterior — mantendo o encapsulamento.
```python
def salvando_dados(self, path):
    ...
```
### 🧪 Testando no pipeline
No script `fusao_mercado_fev.py`:
```python
# Load
path_dados_combinados = 'data_processed/dados_combinados.csv'
dados_fusao.salvando_dados(path_dados_combinados)
print(path_dados_combinados)
```
- Ao executar, é criado corretamente um CSV com 4.447 linhas (1 de cabeçalho).
- Colunas com dados ausentes foram marcadas como `"Indisponível"`.
### 🧹 Refatoração final
- Apagamos funções soltas e **comentamos o código legado**.
- Resultado: pipeline limpo, funcional e **com apenas 36 linhas**!
📦 Resultado Final do Pipeline
```python
# Extract
dados_empresaA = Dados.leitura_dados(path_json, 'json')
dados_empresaB = Dados.leitura_dados(path_csv, 'csv')

# Transform
dados_empresaB.rename_columns(key_mapping)
dados_fusao = Dados.join(dados_empresaA, dados_empresaB)

# Load
dados_fusao.salvando_dados(path_dados_combinados)
```
### 🔁 Vantagens da refatoração
- Código reutilizável e de fácil manutenção.
- Estrutura orientada a objeto clara: atributos + métodos.
- Pronto para uso contínuo mês a mês, bastando mudar os `paths`.
### 🎯 **Desafio**
Melhore os logs! Exiba:
- Nome das colunas lidas.
- Quantidade de linhas por empresa.
- Caminho final salvo.
