
**Ref:** [[Pipeline de dados|Conhecendo os Dados do projeto]]
## 🧪 Criação do Ambiente e Exploração Inicial dos Dados

Com a estrutura de pastas do projeto já criada (`data_raw`, `data_processed`, `notebooks`, `scripts`), o próximo passo foi padronizar o **ambiente de desenvolvimento Python** para garantir consistência entre todas as pessoas da equipe.

### 🔧 Criação de Ambiente Virtual com venv

Para isolar dependências e versões de bibliotecas, foi criado um ambiente virtual dentro da pasta principal `pipeline_dados`:

`python3 -m venv .venv source .venv/bin/activate`

Caso o comando acima não funcione de imediato, foi necessário instalar os pacotes com:

`sudo apt update sudo apt upgrade -y sudo apt install python3-pip -y sudo apt install python3-venv -y`

### 📦 Instalação de Bibliotecas

Após ativar o ambiente virtual `.venv`, foi instalada a biblioteca do **Jupyter Notebook**:

`pip install notebook==7.0.3`

### 💻 Integração com VSCode (via WSL)

No terminal Linux (WSL), o VSCode foi aberto com:

`code .`

No VSCode, foi criada uma célula de notebook dentro da pasta `notebooks` com o nome `exploracao.ipynb`. Certificou-se também de:

- Ativar a extensão Jupyter dentro do WSL.
    
- Selecionar o kernel `.venv (Python 3.10.12)`.
    

### 📂 Leitura Inicial dos Dados

Foi feita a leitura do arquivo `dados_empresaA.json` da pasta `data_raw` com o seguinte código:

`path_json = '../data_raw/dados_empresaA.json'  with open(path_json, 'r') as file:     print(file.readline())`

Essa leitura exibe os dados brutos no formato JSON, confirmando sua estrutura de chaves e valores. Agora, o próximo passo será **tratar esses dados** para que possam ser manipulados com bibliotecas como `json` ou `pandas`.