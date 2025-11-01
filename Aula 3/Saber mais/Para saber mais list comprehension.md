**Ref:** [[Saber Mais|Para saber mais list comprehension]]
### 📌 O que é?
Uma **forma concisa e elegante** de criar listas em Python, usando uma sintaxe compacta baseada em loops e condições.
### 💡 Por que usar?
- 📝 **Concisão**: substitui várias linhas de `for` em uma única expressão.
- ⚡ **Eficiência**: mais rápida que loops tradicionais em muitas situações.
🧪 Exemplo Tradicional
```python
numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
pares = []

for num in numeros:
    if num % 2 == 0:
        pares.append(num)

```
📎 Resultado: `[2, 4, 6, 8, 10]`
🚀 Usando List Comprehension
```python
pares = [num for num in numeros if num % 2 == 0]
```
📎 Mesmo resultado, com **mais clareza** e **menos código**.
🛠️ Estrutura Geral
```python
[expressão for item in coleção if condição]
```
- `expressão`: o que será inserido na nova lista.
- `for item in coleção`: percorre os itens da lista original.
- `if condição` _(opcional)_: filtra os itens que serão incluídos.
### ✅ Conclusão
List Comprehensions ajudam a:
- Escrever código mais **limpo** e **expressivo**.
- **Filtrar e transformar** dados de forma rápida.
- Melhorar a **performance** em casos simples.