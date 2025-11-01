**Ref:** [[Pipeline de dados|Leitura dos Dados Json]]

**Problema inicial:**  
Leitura com `open()` + `readline()` retornava os dados como **string**, dificultando a manipulação.

**Solução aplicada:**
```
import json

with open(path_json, 'r') as file:
    dados_json = json.load(file)
```

- O `json.load()` interpreta o conteúdo do arquivo `.json` e transforma os dados em uma **lista de dicionários**.
- Cada dicionário representa um **registro** (linha) com **chave** (nome da coluna) e **valor**.
**Exemplo de dado convertido:**
```
{
  'Nome do Produto': 'Blush em pó',
  'Categoria do Produto': 'Eletrodomésticos',
  'Preço do Produto (R$)': 79.41,
  'Quantidade em Estoque': 7,
  'Filial': 'Filial 7'
}
```
### ✅ Benefícios dessa abordagem:

- **Facilidade de acesso** aos dados por linha e coluna.
- Possibilidade de usar funções como `type()`, `len()`, slicing de listas, etc.
- Formato ideal para manipulação futura e integração com outros formatos (como CSV).
### 🔜 Próximos passos:

Os dados da **empresa B estão em CSV**.  
Como a biblioteca `json` não serve para este formato, precisaremos de **outra estratégia de leitura e conversão** que facilite o trabalho com os dados.