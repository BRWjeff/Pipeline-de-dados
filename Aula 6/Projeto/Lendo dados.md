**Ref:** [[Pipeline de dados|Lendo dados]]
## 📘 Construção da Classe `Dados`

### 🎯 Objetivo
Transformar funções soltas de leitura de dados em métodos organizados dentro de uma classe `Dados`, integrando o processo de leitura ao pipeline de forma clara e reutilizável.

---
### 🛠️ Etapas Realizadas
#### 1. 🔄 Transformação de Funções em Métodos
- Convertidas: `leitura_json`, `leitura_csv`, `leitura_dados`.
- Remoção de parâmetros redundantes (`path_json`, `tipo_arquivo`).
- Substituição por atributos da instância: `self.path`, `self.tipo_dados`.
#### 2. 📦 Armazenamento Interno dos Dados
- Adicionado `self.dados` dentro do `__init__` chamando `self.leitura_dados()` automaticamente.
#### 3. 📥 Importações Necessárias
- Bibliotecas `json` e `csv` adicionadas no topo do script.

---
### 🧪 Testes Realizados
- Criadas duas instâncias:
    
    - `dados_empresaA = Dados(path_json, 'json')`
        
    - `dados_empresaB = Dados(path_csv, 'csv')`
        
- Impressão de `dados_empresaA.dados` e `dados_empresaB.dados` validou o funcionamento.
---
### ✅ Vantagens Obtidas
- ✂️ Eliminação de variáveis e funções duplicadas no script principal.
- 📚 Organização e reaproveitamento de código com encapsulamento na classe.
- 🔄 Clareza no pipeline, com a lógica de extração centralizada.

---
### 🧩 Observações Técnicas
- `__all__ = ["Dados"]`: garante que, ao importar com `from processamento_dados import *`, apenas a classe `Dados` seja carregada — útil em módulos organizados.
- Atenção ao nome correto do método construtor: `__init__` (com dois underlines antes e depois).
---
### 📌 Próximos Passos
- Refatorar as demais etapas do pipeline para o modelo orientado a objetos.
- Criar novos métodos para tratamento e transformação dos dados dentro da própria classe ou classes auxiliares.