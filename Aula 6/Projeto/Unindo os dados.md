**Ref:** [[Pipeline de dados|Unindo os dados]]
## 🔄 **Transformação de Dados com Programação Orientada a Objetos em Python**

---
### 🔍 **Etapa 1: Verificando a Quantidade de Dados**
#### 📌 Objetivo
Incluir um **atributo** na classe `Dados` para indicar a quantidade de linhas.
#### ✍️ Passos
1. **Copiar a função `size_data()`**
    
    - Arquivo: `fusao_mercado_fev.py`
        
2. **Modificar a função**
    
    - Alterar para método privado com `self`:
```python
def __size_data(self):
    return len(self.dados)
```
3. **Adicionar no construtor**
- No `__init__()`:
```python
self.qtd_linhas = self.__size_data()
```
4.**Testar no script**
- Arquivo: `fusao_mercado_fev.py`
- Exibir com:
```python
print(dados_empresaA.qtd_linhas)
print(dados_empresaB.qtd_linhas)
```
### 🔗 **Etapa 2: Juntando os Dados com `join()`**
#### 📌 Objetivo
Criar um método que combine dois objetos `Dados` e retorne um **novo objeto da classe**.
#### ✍️ Passos

1. **Copiar a função `join()`**
    
    - Original:
```python
def join(dadosA, dadosB):
    combined_list = []
    combined_list.extend(dadosA)
    combined_list.extend(dadosB)
    return combined_list
```
2. **Refatorar para método da classe**
- Atualizado:
```python
def join(dadosA, dadosB):
    combined_list = []
    combined_list.extend(dadosA.dados)
    combined_list.extend(dadosB.dados)
    return Dados(combined_list, 'list')
```
3. **Testar fusão dos dados**
- Criar e exibir o novo objeto:
```python
dados_fusao = Dados.join(dados_empresaA, dados_empresaB)
print(dados_fusao.nome_colunas)
print(dados_fusao.qtd_linhas)
```
### 🧠 **Observações Importantes**
- ❌ Não usamos `self` em `join()` pois ela **não depende da instância atual**, apenas de outras.
- ✅ Ao retornar `Dados(combined_list, 'list')`, o novo objeto reutiliza o pipeline completo.
- 🧹 Código antigo (como `join()` original e contas manuais) pode ser **comentado ou apagado**.
### ✅ **Resumo Final**

| Ação                      | Resultado Esperado                           |
| ------------------------- | -------------------------------------------- |
| `print(dados.qtd_linhas)` | Retorna número de linhas do dataset          |
| `Dados.join(obj1, obj2)`  | Retorna novo objeto `Dados` com dados unidos |
| Tipo `list` adicionado    | Permite fusão sem depender de arquivos reais |
