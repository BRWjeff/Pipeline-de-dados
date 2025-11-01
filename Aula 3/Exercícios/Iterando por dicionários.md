**Ref:** [[Exercícios|Iterando por dicionários]]

Suponha que você está trabalhando em um projeto para gerenciar informações de uma biblioteca. Você tem uma lista contendo dicionários que têm informações sobre vários livros, incluindo título, autor e categoria. Por alguma razão, os nomes das categorias nos dicionários são abreviações, e você precisa substituí-las pelo nome completo da categoria para melhorar a legibilidade.

Lista de dicionários de exemplo:
```python
lista_livros = [
    {
        "titulo": "1984",
        "autor": "George Orwell",
        "categoria": "FIC"
    },
    {
        "titulo": "Uma Breve História do Tempo",
        "autor": "Stephen Hawking",
        "categoria": "SCI"
    }
]
```
Abreviações das categorias:
- FIC: Ficção
- BIO: Biografia
- HIS: História
- SCI: Ciência
- PHI: Filosofia
Diante desse cenário, qual das opções a seguir cria corretamente uma nova lista chamada `livros_atualizados`, iterando sobre `lista_livros` usando o método `.items()` e substituindo a abreviação da categoria pelo nome completo para cada livro?

**_Resposta correta_**

```python
categorias = {"FIC": "Ficção", "BIO": "Biografia", "HIS": "História", "SCI": "Ciência", "PHI": "Filosofia"}
livros_atualizados = []

for livro in lista_livros:
    livro_temp = {}
    for k, v in livro.items():
        if k == "categoria":
            livro_temp[k] = categorias[v]
        else:
            livro_temp[k] = v
    livros_atualizados.append(livro_temp)
```
Nesta opção, para cada `livro` da lista original, cria-se um dicionário temporário. Utilizando o método `.items()`, o código identifica e substitui a abreviação da categoria pelo nome completo apenas quando a chave é "categoria", mantendo as demais chaves e valores inalterados. Ao final da iteração para cada livro, o dicionário temporário atualizado é adicionado a uma nova lista, garantindo a preservação da estrutura original sem modificar diretamente os dicionários na lista original.