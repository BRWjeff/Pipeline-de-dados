
**Ref:** [[Pipeline de dados|União dos Dados]]
### 🎯 Objetivo
Unir os dados das duas empresas em uma **única lista de dicionários**, após correções de estrutura e nomes de colunas, para entregar ao time de BI.
### 🧪 Verificação Inicial
1. 📊 Verificar a quantidade de registros:
```python
len(dados_json)       # → 3123
len(new_dados_csv)    # → 1323
```
🔢 Total esperado após união: **4446 registros**
### 🧱 Etapas da União
1. 🆕 Criar nova lista para os dados unidos:
```python
combined_list = []
```
2. ➕ Adicionar dados da empresa A:
```python
combined_list.extend(dados_json)
```
3. ➕ Adicionar dados da empresa B:
```python
combined_list.extend(new_dados_csv)
```
### ✅ Validação da União
- 📏 Verificar tamanho total:
```python
len(combined_list)  # → 4446
```
- 🔍 Conferir o primeiro registro:
```python
combined_list[0] == dados_json[0]
```
- 🔍 Conferir o último registro:
```python
combined_list[-1] == new_dados_csv[-1]
```
📌 Dica: Use `[-1]` para acessar o último item sem precisar saber o tamanho.
### ⚠️ Observação Importante
O método `.extend()` **não valida compatibilidade entre os dicionários**. Ele apenas une as listas. A responsabilidade de garantir que todos os registros tenham as mesmas colunas e formatos é sua.
### ✅ Conclusão
- Dados foram unidos com sucesso.
- Passamos de duas listas para **uma única lista consolidada com 4446 registros**.
- Tudo está pronto para o próximo passo.
### 📥 Próxima Etapa
Salvar os dados combinados para disponibilizar ao time de BI.
Deseja que eu te ajude a resumir essa etapa de **salvar os dados unidos** também?