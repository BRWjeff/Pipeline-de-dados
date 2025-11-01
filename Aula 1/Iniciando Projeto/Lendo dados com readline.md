**Ref:** [[Pipeline de dados|Lendo dados com readline]]
### 🔍 Lendo os Dados

Com a **estrutura de pastas finalizada** e o **ambiente virtual (.venv)** criado, todas as pessoas da equipe passam a trabalhar com o mesmo padrão, garantindo reprodutibilidade e compatibilidade de pacotes Python.

Agora, iniciamos a **etapa de leitura e análise dos dados brutos**, armazenados em `data_raw`.

#### 📁 Localizando os Dados

O caminho do arquivo JSON da Empresa A é salvo na variável `path_json`:
```
path_json = '../data_raw/dados_empresaA.json'
```
📖 Primeira Leitura com `open()`
A função `open()` é nativa do Python (built-in) e permite abrir arquivos. Utilizamos `with open()` com o modo `'r'` (read) para ler o conteúdo:
```
    with open(path_json, 'r') as file:
    dados = file.readline()
```

Armazenamos o conteúdo na variável `dados`, sem exibir de imediato

📄 Analisando o Retorno
Ao exibir `dados`, vemos que o retorno é uma **string longa**:
```
print(dados)
# ou
dados
```

**Exemplo parcial do retorno:**
```
'{"Nome do Produto": "Blush em pó", "Categoria do Produto": "Eletrodomésticos", ...}'
```
**Confirmamos o tipo com `type(dados)`, que retorna:**
```
<class 'str'>
```
Ou seja, embora o conteúdo seja um JSON, ainda está em formato de texto.
#### ❌ Limitação da String

Quando tentamos acessar partes da variável, como:
```
dados[10]
```
Recebemos apenas um **caractere individual**, o que não é útil para análise tabular.
#### ✅ Conclusão e Próximos Passos

O conteúdo está em formato **string**, mas queremos que o Python o interprete como um **objeto estruturado (dict/list)**, típico de dados JSON. Precisamos convertê-lo para um formato manipulável (como um dicionário), que permita acessar **linhas, colunas e registros** de forma eficiente.

Na próxima etapa, vamos trabalhar essa conversão, buscando uma estrutura de dados mais adequada para análise.