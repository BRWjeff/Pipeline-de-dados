**Ref:** [[Saber Mais|Para saber mais métodos e atributos públicos e privado]]
## 🧠 **POO em Python – Métodos e Atributos Públicos e Privados**
### 🎯 **Objetivo**
Entender como funcionam os **métodos** e **atributos públicos e privados** dentro da programação orientada a objetos em Python.

---
### 🧱 **Conceitos Básicos**
- **Classe**: modelo que define o comportamento e os dados.
- **Objeto**: instância de uma classe.
- **Atributo**: variável dentro da classe.
- **Método**: função dentro da classe.

---
### 🌐 **Métodos e Atributos Públicos**
🔓 **Acessíveis de qualquer lugar** — dentro ou fora da classe.
```python
class MinhaClasse:
    def metodo_publico(self):
        print("Sou público")

objeto = MinhaClasse()
objeto.metodo_publico()  # ✅ permitido
```
🧩 **Usado para interagir com a classe de forma controlada.**
### 🔐 **Métodos e Atributos Privados**
🔒 **Não devem ser acessados fora da classe diretamente.**  
✅ Usam prefixo **duplo sublinhado `__`**.
```python
class MinhaClasse:
    def __init__(self):
        self.__atributo_privado = 10

    def __metodo_privado(self):
        print("Sou privado")
```
👎 **Evite fazer isso, mas é possível**:
```python
print(objeto._MinhaClasse__atributo_privado)
objeto._MinhaClasse__metodo_privado()
```
🧠 _Privacidade em Python é por convenção, não é obrigatória pelo interpretador._
### 🧭 **Boas Práticas**
✅ Use:
- `atributo` → público
- `_atributo` → protegido (sugere uso interno)
- `__atributo` → privado (oculta o nome da variável)
❗ Evite:
- Acessar diretamente atributos privados
- Criar privacidade desnecessária
### ✅ **Resumo Final**

|Tipo|Prefixo|Visibilidade|Exemplo|
|---|---|---|---|
|Público|nenhum|total|`self.nome`|
|Protegido|`_`|interna/subclasses|`self._nome`|
|Privado|`__`|só na classe|`self.__nome`|
