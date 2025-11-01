
**Ref:** [[Pipeline de dados|Leitura dos Dados csv]]
## 🗂️ Leitura de dados CSV no Python

### 📌 Objetivo

Ler e explorar os dados da empresa B, que estão em formato CSV, utilizando Python.

📥 **Passo 1 - Armazenar o caminho do arquivo**
```ini
path_csv = '../data_raw/dados_empresaB.csv'
```
📁 Salvamos o local do CSV da mesma forma que fizemos com o JSON da empresa A.
### 🔍 **Passo 2 - Explorar métodos de leitura com `open()`**

Tentativa inicial com `readline()` não atendeu bem. Testamos agora:
```python
with open(path_csv, 'r') as file:
    print(file.readlines())
```
📋 Resultado: Uma **lista** de strings, onde cada linha do CSV é um item.

### 📌 **Passo 3 - Acessar registros específicos**

Explorar a lista retornada com índices:
```python
with open(path_csv, 'r') as file:
    print(file.readlines()[0])
    print(file.readlines()[1])
```
🧾 Identificamos:
- `linha 0` = nomes das colunas.
- `linha 1` = valores do primeiro produto.
💾 **Passo 4 - Armazenar em variável para análise**
```csharp
with open(path_csv, 'r') as file:
    dados_csv = file.readlines()
```
📌 Agora é possível acessar linhas como `dados_csv[0]` e `dados_csv[1]`.
### ⚠️ Limite do método `readlines()`

❗ Os dados continuam sendo **strings inteiras por linha**, dificultando o acesso direto aos campos (colunas).  
🔎 Exemplo: `dados_csv[1][0]` retorna apenas o primeiro caractere da string.

### 🧠 Conclusão

- O método `readlines()` **separa por linha**, mas **não separa os campos (colunas)**.
- Como os dados são CSV (valores separados por vírgula), será necessário usar uma abordagem mais adequada — como o **módulo `csv` do Python** ou a **biblioteca `pandas`** para processar colunas corretamente.