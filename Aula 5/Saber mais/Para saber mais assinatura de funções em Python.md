**Ref:** [[Saber Mais|Para saber mais assinatura de funções em Python]]
#### 📌 **O que é uma assinatura de função?**

A assinatura de uma função define **como ela deve ser usada**. Inclui:
- 🏷️ **Nome da função**
- 🧾 **Parâmetros recebidos**
- 🎯 **Valor de retorno** (opcional)
🧱 **Estrutura da assinatura**
```python
def nome_da_funcao(param1, param2, ...):
```
- 📛 `nome_da_funcao`: Identificador da função.
- 🧩 `param1, param2, ...`: Parâmetros esperados.
- 🔁 `return`: Define o valor que a função retorna (opcional).
💡 **Exemplo prático**
```python
def somar(a, b):
    resultado = a + b
    return resultado
```
- 🔢 Recebe dois parâmetros: `a` e `b`
- ➕ Realiza a soma
- 🔄 Retorna o resultado
📞 **Chamada da função:**
```python
resultado = somar(3, 5)
print(resultado)  # Saída: 8
```
#### 🎯 **Importância da assinatura**
- 📚 **Documenta** como a função deve ser chamada.
- 🧠 **Facilita o entendimento** e a reutilização.
- ✅ Ajuda a evitar erros de uso.
