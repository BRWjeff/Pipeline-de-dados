**Ref:** [[Pipeline de dados|Combinando os dados]]

📊 **Objetivo da Etapa**  
Juntar e verificar a quantidade de dados provenientes de duas fontes diferentes (JSON e CSV) após a leitura e tratamento.

🛠️ **Ações Realizadas**

- Criação da função `size_data(dados)` para retornar o tamanho de uma lista.  
    Mesmo simples, permite adaptação futura do código sem refatorar chamadas.
    
- Uso dessa função para exibir o tamanho dos dados JSON e CSV após leitura.
    
- Criação da função `join(dadosA, dadosB)` que une duas listas usando `extend()` e retorna o conjunto combinado.
    

🧪 **Testes e Verificações**

- Após unir os dados, utilizou-se as funções `get_columns()` e `size_data()` para validar nome das colunas e quantidade total de dados.
    
- Impressão no terminal dos resultados de nome das colunas e tamanho dos dados antes e depois da fusão.
    

📦 **Resultado Final**  
Os dados foram unidos com sucesso em uma nova lista chamada `dados_fusao`, validando que a junção foi feita corretamente.

🚀 **Próximos Passos**  
Avançar para a terceira etapa do pipeline, onde será feita a disponibilização dos dados já tratados. Isso incluirá funções de extração, transformação, carregamento e fornecimento.