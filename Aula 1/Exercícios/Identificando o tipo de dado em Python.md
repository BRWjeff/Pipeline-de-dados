**Ref:** [[Exercícios|Identificando o tipo de dado em Python]]

Você trabalha no Bytebank Banco Digital !

Depois de solicitar algumas orientações, você acaba de receber o seguinte email interno em sua caixa de entrada:

> Olá time de engenharia de dados. Precisamos processar uma quantidade enorme de dados. Recentemente, foi implementada uma função para ler um arquivo JSON (JavaScript Object Notation). No entanto, embora os dados estejam sendo lidos, não é possível manipular e identificar as linhas e as colunas. Para entender melhor esse problema é importante entender que tipo está representando esses dados que estão salvos na variável **dados_json**. Neste momento, precisamos da sua ajuda nisso.
> 
> Atenciosamente,
> 
> Equipe do Bytebank Banco Digital

Pergunta:

Como você identificaria o tipo de dado que estamos lidando ao usar a função `readline()` para ler nosso arquivo JSON e salvar na variável **dados_json**?

***Resposta correta***

```
print(type(dados_json))
```
Este código irá imprimir o tipo de dados que `dados_json` é. Isso nos ajudará a entender o que exatamente `readline()` está retornando.