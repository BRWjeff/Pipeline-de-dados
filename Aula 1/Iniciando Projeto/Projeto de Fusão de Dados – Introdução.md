**Ref:** [[Pipeline de dados|Utilização de bibliotecas como `csv`, `json`]]

Somos o time de Engenharia de Dados responsável por integrar as informações de duas grandes empresas do varejo que se fundiram recentemente. O objetivo é combinar os dados de vendas da **Empresa A (JSON)** e da **Empresa B (CSV)**, permitindo que os times de Analytics e BI gerem relatórios e insights para a liderança.

Nosso trabalho envolve:

- Coletar os dados das duas fontes.
    
- Tratar diferenças de estrutura (colunas, nomes de campos etc.).
    
- Consolidar em um único conjunto de dados padronizado.
    
- Garantir que esse processo seja **reprodutível** mensalmente.
    

### 🖥️ Ambiente de Desenvolvimento

Para garantir consistência entre a equipe, optamos pelo uso do **Preparando o Ambiente WSL2 (Windows Subsystem for Linux)**, que nos permite simular um ambiente Linux no Windows. Alternativamente, o projeto pode ser iniciado em uma máquina Linux nativa ou, com algumas limitações, no **Google Colab**.

### 🗂️ Estrutura do Projeto

Dentro do terminal (via WSL), criamos a seguinte estrutura de pastas com o comando `mkdir`:

`pipeline_dados/
`data_raw/           # Dados brutos das empresas
`data_processed/     # Dados tratados e unificados
`notebooks/          # Notebooks de exploração
`scripts/            # Scripts automatizados`
### 📥 Dados Utilizados

Os dados estão disponíveis no GitHub e foram baixados com o comando `wget`:

- `dados_empresaA.json` – formato JSON (provavelmente de API).
    
- `dados_empresaB.csv` – formato CSV (possivelmente exportado de banco de dados).
    

### ▶️ Próximos Passos

Após criar a estrutura e baixar os dados, o foco será **explorar, padronizar e combinar os dados**, utilizando **Jupyter Notebooks** para análise e documentação.