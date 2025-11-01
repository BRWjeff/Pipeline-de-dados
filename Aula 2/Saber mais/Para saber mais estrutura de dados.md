**Ref:** [[Saber Mais|Para saber mais estrutura de dados]]
### 🎯 Objetivo

Compreender as principais **estruturas de dados** em Python e como elas se relacionam com os formatos CSV e JSON.

---

## 📋 **1. Listas (`list`)**
- Armazenam **coleções ordenadas**.
- Permitem acesso por **índice** (começa em 0).
- São **mutáveis** (podem ser alteradas)
```python
minha_lista = [1, 2, 3, 4, 5]
print(minha_lista[0])  # 1
```
🟢 Útil para dados sequenciais.
## 🗂️ **2. Dicionários (`dict`)**
- Estrutura de **pares chave-valor**.
- Acesso por **chaves nomeadas**.
- Ideal para representar **atributos de um objeto**.
```python
meu_dicionario = {'nome': 'João', 'idade': 30, 'cidade': 'São Paulo'}
print(meu_dicionario['cidade'])  # São Paulo
```
🟡 Excelente para dados **estruturados e nomeados**.
## 🔒 **3. Tuplas (`tuple`)**

- Semelhantes às listas, mas **imutáveis**.
- Definidas com **parênteses** `()`.
```python
minha_tupla = (1, 2, 3)
```
🔵 Útil para **dados fixos** que não devem ser alterados.
## 🔁 **4. Conjuntos (`set`)**
- **Coleção não ordenada** de **valores únicos**.
- Elimina automaticamente elementos duplicados.
```python
meu_conjunto = {1, 2, 3}
```
🟣 Ideal para **verificações de pertencimento** e **operações de conjunto**.
## 🔤 **5. Strings (`str`)**
- **Sequências de caracteres**.
- Amplamente utilizadas na manipulação de textos.
```python
minha_string = "Olá, mundo!"
```
⚪ Base para muitos dados de entrada/saída.
# 📂 Representação de Formatos

### 📄 **CSV (Comma-Separated Values)**
- Representado como **lista de listas**:
```python
dados_csv = [
    ["Nome", "Idade", "Cidade"],
    ["João", 30, "São Paulo"],
    ["Maria", 25, "Rio de Janeiro"]
]
```
🔍 Cada linha = uma lista | Cada célula = valor dentro da lista.
### 🧾 **JSON (JavaScript Object Notation)**
- Representado como **dicionários e listas aninhados**:
```python
dados_json = {
    "pessoa": {
        "nome": "João",
        "idade": 30,
        "cidade": "São Paulo"
    }
}
```
🔗 Estrutura hierárquica, ideal para **dados complexos e organizados**.
### 🧠 **Resumo Final**

✅ Python oferece:

- Listas → para dados ordenados.
- Dicionários → para dados nomeados.
- Combinações → para representar **CSV e JSON** eficientemente.
📌 A escolha da estrutura ideal depende de:
- Tipo de dado.
- Operações desejadas.
- Facilidade de leitura e manutenção.