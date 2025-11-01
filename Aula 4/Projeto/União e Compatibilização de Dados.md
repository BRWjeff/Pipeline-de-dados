Ref: [[Pipeline de dados|União e Compatibilização de Dados]]

**✔️ Objetivo Concluído:**  
Unificamos os dados da Empresa A (JSON) e da Empresa B (CSV) com sucesso. Ambos os conjuntos agora possuem a mesma estrutura: número de colunas e linhas compatíveis.
## 💾 Salvamento dos Dados
**📍 Caminho de destino:**  
`../data_processed/dados_combinados.csv`
**🛠️ Método utilizado:**  
Uso de `csv.writer` em vez de `DictWriter` para salvar os dados como listas (não dicionários).
```python
with open(path_dados_combinados, 'w') as file:
    writer = csv.writer(file)
    writer.writerows(dados_combinados_tabela)
```
## 🧠 Aprendizados Técnicos

**📌 Por que evitar o DictWriter?**  
Queríamos escrever os dados como listas diretas (já estavam estruturados em listas).

**📚 Importância de bibliotecas:**
- Abstraem complexidades.
- São otimizadas e reutilizáveis.
- Devemos saber como funcionam para escolher a ferramenta certa conforme o volume de dados.
## 🔍 Verificação
**🔎 Resultado:**  
Arquivo salvo corretamente com cabeçalho e dados compatíveis (ex: 6 colunas por linha).
📂 Exemplo:
```csv
Nome do Produto,Categoria do Produto,Preço...,...
Blush em pó,Eletrodomésticos,79.41,...
...
Sombra de olhos,Eletrônicos,41.73,...,2022-11-21...
```
## 🧩 Reflexões e Próximos Passos
**⚠️ Problema:**  
O notebook ainda está em formato exploratório, com:
- Códigos que causam erro
- Falta de comentários
- Ausência de documentação clara
**🚧 Consequência:**  
Não é possível reutilizar o processo facilmente (nem por outras pessoas, nem por você no futuro
## 🧱 Próxima Etapa
**🎯 Transformar em Pipeline de Dados**  
👉 Refatorar o notebook para torná-lo:
- Reproduzível
- Automatizável
- Bem documentado
**📌 Status atual:**  
🟡 Em andamento — próxima atividade: refatoração.