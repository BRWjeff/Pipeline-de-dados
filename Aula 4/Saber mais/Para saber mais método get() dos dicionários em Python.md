**Ref:** [[Saber Mais|Para saber mais método get() dos dicionários em Python]]
### 🔍 O que é?
O método `get()` é uma forma segura de acessar valores em um dicionário Python, evitando erros quando uma chave não existe.
🧪 Exemplo prático
```python
pessoa = {
    "nome": "Ana",
    "idade": 30
}

pessoa.get("nome")        # Retorna: 'Ana'
pessoa.get("altura")      # Retorna: None
pessoa.get("altura", 160) # Retorna: 160
```
## ✅ Vantagens
### 🔐 **Acesso seguro**
Evita `KeyError` ao acessar chaves inexistentes.
### ⚙️ **Flexibilidade**
Permite definir um valor padrão para chaves ausentes.
### 🧹 **Código limpo**
Evita a necessidade de verificações com `if` ou `try/except`.
## 🧭 Quando usar?
- Ao trabalhar com dados incertos ou incompletos.
- Em situações onde é preferível um valor padrão ao invés de erro.
- Na união ou transformação de dados de múltiplas fontes (como JSON ou CSV com campos diferentes).