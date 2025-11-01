**Ref:** [[Pipeline de dados|Tratamento de Dados DIC Python]]

**Objetivo:** Unificar duas bases de dados (JSON + CSV) de empresas diferentes e tratar campos ausentes antes da disponibilização final.
### 📥 **Leitura e Armazenamento**
- Os dados foram combinados na lista `combined_list`.
    
- Diferença de campos entre empresas detectada:
    
    - Empresa A (JSON): Sem `"Data da Venda"`.
    
    - Empresa B (CSV): Com `"Data da Venda"`.
### 🔍 **Diagnóstico do Erro**

- 🛑 **Erro:** `KeyError: 'Data da Venda'`
- 📌 Motivo: `DictWriter` exige campos uniformes, e a ausência da chave em alguns registros causou falha.
### 🧪 **Testes no Notebook**
- Acesso direto com colchetes `[]` gera erro quando a chave não existe.
- Uso do método `.get()` evita erro e permite retorno customizado.
```python
combined_list[0].get('Data da Venda', 'Indisponível')
```
### 🛠 **Solução Adotada**
- ✅ Utilizar `.get()` com valor padrão `"Indisponível"` nos registros da empresa A.
- 🎯 Garantir uniformidade estrutural: todos os dicionários com as mesmas 6 chaves.
### 📊 **Decisão Estratégica**
- ❌ Não solicitar a coluna à empresa A (processo demorado).
- ✅ Preservar a coluna da empresa B (essencial para métricas no dashboard).
- 🧩 Adicionar `"Data da Venda": "Indisponível"` nos dados da empresa A para manter integridade.
### 🏁 **Próximos Passos**
- Aplicar o tratamento na base antes da exportação.
- Garantir que todos os registros tenham campos consistentes.
- Validar com time de analytics se abordagem atende ao esperado.