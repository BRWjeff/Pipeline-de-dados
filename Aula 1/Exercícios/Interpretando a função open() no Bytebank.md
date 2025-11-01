**Ref:** [[Exercícios|Interpretando a função open() no Bytebank]]
 
**Você é a pessoa desenvolvedora do Bytebank, um banco digital em rápido crescimento. Recentemente, você foi incumbido de desenvolver um script em Python para ler um arquivo .json que contém dados transacionais dos clientes do banco. Para fazer isso, você precisa usar a função open() do Python.**

**Você criou o seguinte script em Python:**

```python
with open('transacoes.json', 'r') as arquivo:
    print(arquivo.readline())
```

## Pergunta

Qual é a proposta do script que você acabou de escrever?

Resposta correta

``O script lê toda a primeira linha no arquivo 'transacoes.json' e a imprime.