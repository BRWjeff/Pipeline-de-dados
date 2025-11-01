
**Ref:** [[Pipeline de dados|Leitura de dados]]
#### 🧩 **Objetivo**
Unificar duas bases de dados de empresas diferentes (JSON da empresa A + CSV da empresa B) em um único arquivo CSV para análise da equipe de BI.
#### ✅ **Atividades Realizadas**

- 📥 **Leitura de arquivos**:
    
    - `dados_empresaA.json` (JSON)
        
    - `dados_empresaB.csv` (CSV)
        
- 🛠️ **Conversão e consolidação** em um único CSV.
    
- 📤 **Disponibilização do arquivo final** para a equipe de BI.
#### ⚠️ **Problemas Identificados**
- ❌ Notebook de exploração pouco documentado.
- ❌ Muitas tentativas e erros mantidos no código final.
- ❌ Código difícil de reutilizar no mês seguinte.
- ❌ Dificuldade para outros membros da equipe entenderem o pipeline.
#### 🔁 **Solução Proposta**
- 🧹 **Refatoração completa** do notebook em formato de script Python.
- 🗂️ Organização em pastas:
    
    - Pasta `scripts` já existente foi utilizada.
        
- 📄 Nomeação padronizada:
    
    - Ex: `fusao_mercado_fev.py` (indica fusão + área + mês)
#### 🧱 **Estrutura do Script**
1. 🔃 **Imports** (`json`, `csv`)
    
2. 🧩 **Funções criadas:**
    
    - `leitura_json(path)`
        
    - `leitura_csv(path)`
        
    - `leitura_dados(path, tipo_arquivo)` ✅ função genérica
        
3. 📍 **Execução principal:**
    
    - Define paths
        
    - Chama funções de leitura
        
    - Imprime primeiras linhas como validação
#### 💡 **Boas práticas aplicadas**

- 🧠 Uso de funções para modularização.
    
- 🧼 Separação entre código de import, funções e execução principal.
    
- 🧪 Manutenção do mesmo output da exploração original, validando consistência.
    
- 🔁 Simplificação do uso com `leitura_dados()` (abstração do tipo de arquivo).
#### 🛤️ **Próximos Passos**

- 🔧 Iniciar etapa de **transformação de dados**.
    
- 📊 Gerar relatório com contagem de registros para validação da unificação.
    
- 🧰 Melhorar robustez e reusabilidade do pipeline para execuções mensais.