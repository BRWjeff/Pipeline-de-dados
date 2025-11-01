**Ref:** [[Exercícios|Criando a estrutura de pastas para o projeto de fusão das clínicas]]

**Você está trabalhando em um projeto em que duas clínicas médicas, a Clínica Sanare e a Clínica Reviver, estão passando por um processo de fusão. Você está inserido no time de Engenharia de Dados como responsável por disponibilizar as informações de ambas as clínicas de uma maneira segura, reprodutível e ágil. No entanto, esses dados estão contidos em dois arquivos de origens diferentes e podem ser potencialmente incompatíveis. Como solução, você optou por utilizar o WSL para acessar uma máquina Linux virtual onde deverá criar uma estrutura de pastas para o projeto. O projeto inclui a criação de um ambiente virtual Python, a realização do download dos dados e o salvamento das etapas de trabalho em um script que pode ser compartilhado com toda a equipe.**

**No intuito de organizar os dados das clínicas no ambiente Linux, qual seria a sequência de comandos correta para criar pastas com nomes de 'projeto_clínicas', 'dados_brutos', 'scripts', 'dados_editados' e 'notebooks', respectivamente?**

**_Resposta correta_** 

#```python
mkdir Documentos/projeto_clínicas
cd Documentos/projeto_clínicas
mkdir dados_brutos
mkdir scripts
mkdir dados_editados
mkdir notebooks
```
