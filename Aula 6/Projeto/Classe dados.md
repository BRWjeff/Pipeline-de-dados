**Ref:** [[Pipeline de dados|Classe dados]]
## 🧩 Objetivo

Nosso objetivo foi **unir os dados** da empresa A com os da empresa B.  
✅ **Resultado:** Dados unificados e entregues ao time de Analytics.

---
## ⚙️ Refatoração do Processo
Estamos trabalhando para tornar esse processo **reproduzível por qualquer pessoa do time**, com um **pipeline automatizado**.
- 💻 Código foi migrado de notebook para script.
- 📏 O script tem 116 linhas, várias funções e muitas variáveis.
---
## 🧠 Desafio Atual
O script ainda está **complexo** para ser reutilizado.  
Solução proposta: **Orientação a Objetos**.

---
## 🧱 Conceito: Classe `Dados`
Queremos que o pipeline entenda automaticamente que um conjunto de dados:
- Tem nome de colunas
- Tem tipo (JSON, CSV)
- Tem caminho de origem
- Tem métodos para renomear colunas, unir dados, etc.

🔧 Solução: **Criar uma classe que represente os dados**
## 🏗️ Criação da Classe `Dados`
📂 Criar o script `processamento_dados.py` dentro da pasta `scripts`.
### Estrutura inicial:
```python
class Dados:
    def __init__(self, path, tipo_dados):
        self.path = path
        self.tipo_dados = tipo_dados
```
- `__init__` é o método **construtor** da classe.
- `self` representa o próprio objeto instanciado.
- Os atributos são: `path` e `tipo_dados`.
## 🧪 Testando a Classe
No script `fusao_mercado_fev.py`:
### 👇 Importação
```python
from processamento_dados import Dados
```
🧬 Instanciação
```python
dados_empresaA = Dados(path_json, 'json')
```
🔍 Verificando o objeto
```python
print(dados_empresaA.path)
```
✅ Resultado esperado: Caminho do arquivo `data.raw/dados_empresaA.json`
## 🔄 Próximos passos
Transformar funções como `leitura_json()` e `leitura_csv()` em **métodos** da classe `Dados`, para que fiquem encapsuladas no próprio objeto.
📌 Exemplo de método futuro:
```python
def ler(self):
    if self.tipo_dados == 'json':
        ...
```
