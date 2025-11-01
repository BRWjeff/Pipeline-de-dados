**Ref:** [[Exercícios|Funções e métodos]]

O novo desenvolvedor da equipe de engenharia de dados analisou nosso código legado e encontrou alguns códigos comentados, mas não soube identificar a diferença entre o antigo pipeline e o novo pipeline. Nosso papel, neste momento, é ajudá-lo a identificar essa questão adequadamente para que ele possa viabilizar a solução deste problema. Por isso, considere:
```bash
# dados_json = leitura_dados(path_json,'json')
# nome_colunas_json = get_columns(dados_json)
# tamanho_dados_json = size_data(dados_json)

dados_empresaA = Dados.leitura_dados(path_json, 'json')
print(dados_empresaA.nome_colunas)
print(dados_empresaA.qtd_linhas)
```
Qual a diferença da função leitura_dados e do método leitura_dados utilizado atualmente no pipeline ?

**_Resposta correta_**

A primeira leitura_dados se trata de uma função, que recebe parâmetros e retorna uma estrutura de dados. Já o segundo é um método da classe Dados, que executa a leitura e armazena dentro do objeto criado os dados lidos.

Exatamente, o primeiro leitura_dados, recebe parâmetro e retorna a estrutura de dados lida, não armazenando nada, encerrando seu processo após o uso. Já o segundo se trata de um método da classe Dados, que é capaz de ler e armazenar as informações dentro do objeto da classe.