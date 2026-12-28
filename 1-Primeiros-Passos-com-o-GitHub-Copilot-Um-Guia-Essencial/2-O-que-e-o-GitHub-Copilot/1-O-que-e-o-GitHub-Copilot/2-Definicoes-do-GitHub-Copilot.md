# Definições do GitHub Copilot

Resumo da aula com **Pablo Lopes** sobre o que é (e o que **não** é) o GitHub Copilot, como ele funciona por meio de **tokens** e quais são suas principais funcionalidades.

## Copiloto, não piloto

- **O que é:** um **assistente de código de IA** (*AI pair programmer*) que ajuda a escrever código mais rápido e com menos esforço, permitindo focar na resolução de problemas e arquitetura.
- **O que não é:** não é um programador automático nem o tomador de decisão. O desenvolvedor continua responsável por **lógica, arquitetura, documentação, revisão e pelo output final** (sem isso, é fácil gerar *spaghetti code*).

## Como funciona por baixo dos panos: Tokens

- Modelos de linguagem (LLMs/SLMs) não enxergam palavras diretamente — eles dividem o texto/código em **tokens** e mapeiam cada token para um **identificador numérico**.
- A partir do *prompt* (contexto de entrada), o modelo prevê sucessivamente qual é o **próximo token** mais provável, gerando o código em alta velocidade até atingir um ponto lógico de parada.
- Exemplo em Python:
  ```python
  def hello_world():
      print("Hello World")
  ```
  O modelo tokeniza palavras-chave, espaços, identificadores e pontuação, gerando a estrutura inteira com base nos padrões aprendidos.

## Principais funcionalidades

- **Sugestão de código na IDE** (a partir de código parcial ou comentários).
- **Copilot Chat** para tirar dúvidas e iterar sobre o código.
- **Ajuda na linha de comando (CLI)**.
- **Recursos Enterprise** (ex.: descrição/resumo de Pull Requests e *Knowledge Bases*).

## Impacto na prática (estudos de caso citados na aula)

- **Duolingo:** relato de ~25% de aumento na velocidade de desenvolvimento, redução de tempo em revisão de código e criação de Pull Requests (junto ao uso de Codespaces).
- **Accenture:** altos índices de adoção e satisfação entre desenvolvedores que utilizam o Copilot no dia a dia.

> **Conclusão:** o GitHub Copilot acelera o desenvolvimento, mas exige maturidade em lógica, documentação e **arquitetura**.
