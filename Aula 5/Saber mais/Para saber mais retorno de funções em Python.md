**Ref:** [[Saber Mais|Para saber mais retorno de funções em Python]]
### 🔁 Retorno de Funções em Python
O retorno de funções permite que uma função **devolva um valor** após sua execução. Isso é útil para obter resultados que podem ser reutilizados em outras partes do programa, por meio da instrução `return`.
🧱 Estrutura Básica
```python
def nome_da_funcao(parametro1, parametro2, ...):
    # Código da função
    return valor_de_retorno
```
- `nome_da_funcao`: nome da função.
- `parametros`: valores que entram como entrada.
- `valor_de_retorno`: o dado que será devolvido (pode ser qualquer tipo: int, float, string, lista, dicionário etc.).
➕ Exemplo com Retorno
```python
def somar(a, b):
    resultado = a + b
    return resultado

resultado_da_soma = somar(3, 5)
print(resultado_da_soma)  # imprime 8
```
A função **retorna** o resultado da soma entre `a` e `b`.
🚫 Funções sem Retorno
Nem todas as funções precisam retornar algo. Algumas apenas executam uma ação:
```python
def exibir_mensagem():
    print("Olá, mundo!")

exibir_mensagem()  # imprime "Olá, mundo!"
```
Não há `return`. A função apenas exibe algo na tela.
🔄 Utilização de Retorno em Expressões
```python
resultado_da_soma = somar(3, 5)
resultado_duplicado = resultado_da_soma * 2
print(resultado_duplicado)  # imprime 16
```
O valor retornado pode ser armazenado ou **utilizado diretamente em expressões matemáticas**.
### 📌 Conclusão
O retorno de funções:
- Torna o código **modular** e reutilizável.
- Permite **encadear operações** com base nos valores obtidos.
- É fundamental para escrever **funções produtivas e organizadas**.