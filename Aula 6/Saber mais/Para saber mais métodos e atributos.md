**Ref:** [[Saber Mais|Para saber mais métodos e atributos]]
## 🧱 Métodos e Atributos em Python

### 🔹 Atributos (Características)

- 📦 **O que são?**  
    Variáveis que armazenam o **estado** de um objeto.
    
- 🔁 **Comportamento:**  
    Cada instância da classe pode ter **valores diferentes** para os atributos.
    
- 🧪 **Exemplo:**pode ter valores diferentes para seus atributos.
    
    Exemplo:
```python
class Pessoa:
    def __init__(self, nome, idade):
        self.nome = nome      # 🏷️ Atributo nome
        self.idade = idade    # 📅 Atributo idade

pessoa1 = Pessoa("Alice", 30)
pessoa2 = Pessoa("Bob", 25)

print(pessoa1.nome)   # ➡️ Alice
print(pessoa2.idade)  # ➡️ 25
```
### 🔹 Métodos (Comportamento)

- 🔧 **O que são?**  
    Funções definidas dentro de uma classe, que **agem sobre os atributos**.
    
- 📞 **Chamados através do objeto:**  
    `objeto.metodo()`
    
- 🧪 **Exemplo:**
```python
class Calculadora:
    def __init__(self):
        self.resultado = 0  # Atributo resultado inicializado com zero

    def soma(self, num):
        self.resultado += num  # Método para somar ao resultado

    def subtracao(self, num):
        self.resultado -= num  # Método para subtrair do resultado

calc = Calculadora()
calc.soma(5)
calc.subtracao(2)

print(calc.resultado)  # Saída: 3
```
### 📌 Resumo Final
- 🧬 **Atributos:** definem o _estado_ do objeto (ex: nome, idade, resultado).
- 🛠️ **Métodos:** definem o _comportamento_ do objeto (ex: somar, subtrair).
- 💡 Python é flexível quanto ao controle de acesso (público/privado), mas é importante seguir boas práticas.