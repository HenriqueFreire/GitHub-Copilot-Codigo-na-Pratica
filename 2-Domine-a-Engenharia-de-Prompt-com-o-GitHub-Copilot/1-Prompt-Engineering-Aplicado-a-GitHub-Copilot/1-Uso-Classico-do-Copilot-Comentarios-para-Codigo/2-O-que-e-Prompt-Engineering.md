# O que é Prompt Engineering

Resumo da aula com **Pablo Lopes** definindo o que é um **prompt**, o que é **engenharia de prompt** em sistemas estatísticos (LLMs/SLMs) e a primeira técnica prática: **do geral ao específico**.

## O que é um Prompt e Prompt Engineering

- **Prompt:** qualquer requisição ou entrada enviada a um LLM/SLM (como o GitHub Copilot).
- **Engenharia de prompt:** conjunto de técnicas para aumentar a probabilidade de obter a **saída específica desejada** a partir de um sistema probabilístico/estatístico — não é "mágica", é matemática e previsão de tokens.
- **Princípio central:** *trust, but verify* (**confie, mas verifique**). A IA pode gerar bons trechos na maioria das vezes, mas ainda exige leitura crítica e revisão de código.

## Tokenização e padrões de linguagem

- O texto do prompt é convertido em **tokens** (números/IDs) que servem de entrada para o modelo prever o próximo token.
- Mudanças na forma de escrever, pontuação, quebras de linha ou idioma alteram os IDs de tokens e, consequentemente, o padrão de resposta gerado.

## Técnica: do geral ao específico

Ao pedir uma função ou trecho de código por comentários, ser vago abre espaço para decisões arbitrárias da IA. Especificar requisitos evita retrabalho:

1. **Prompt vago (geral):** *"Escreva uma função que indica se um número é par."*
   - Gera algo básico (`return num % 2 == 0`), sem validações nem tratamento de erros.
2. **Prompt específico:** *"Recebe um número inteiro; retorna `True` se for par, `False` se for ímpar; se não for inteiro, lance um `TypeError` (ou `ValueError`); se for zero, lance um `ValueError`."*
   - Direciona tipos de retorno, exceções e casos de borda — funcionando como uma **especificação de produto**.

## Dica prática para saídas ruins

- Quando o Copilot sugere uma string em vez de uma exceção (`raise ValueError(...)`), refinar o comentário com termos técnicos exatos (ex.: *"lance um erro"*) ou adicionar uma quebra de linha para mudar a entrada costuma melhorar a geração.
- Ainda assim, conhecer a **documentação oficial da linguagem** é essencial para saber o que exigir e validar o resultado.
