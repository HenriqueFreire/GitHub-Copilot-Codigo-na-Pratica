# Learning Shots (Zero-shot, One-shot e Few-shot)

Resumo da aula com **Pablo Lopes** sobre o uso de **exemplos no prompt** (*learning shots*) para moldar o formato e o comportamento das respostas do GitHub Copilot, além da técnica de **Task Breaking**.

## O que são *Learning Shots*

LLMs são excelentes em completar padrões. Ao fornecer exemplos dentro do prompt, você orienta o modelo sobre **como processar a entrada e qual formato de saída retornar**.

| Técnica | Quantidade de exemplos | Quando usar |
|---|---|---|
| **Zero-shot** | 0 exemplos | Tarefas simples e diretas, apenas descrevendo o objetivo. |
| **One-shot** | 1 exemplo | Quando há um formato específico de entrada/saída que precisa ficar claro. |
| **Few-shot** | Vários exemplos | Quando existem múltiplos formatos, exceções ou padrões mais complexos (ex.: datas em formatos diferentes como `DD/MM/YYYY`, `DD-MM-YYYY`, `DD/MM/YY`). |

## Exemplo prático: extração de datas com regex

1. **Zero-shot:** pedir *"ache todas as datas em uma string"* faz o Copilot gerar uma regex simples que captura apenas `DD/MM/YYYY`.
2. **One-shot / Few-shot:** ao informar explicitamente os formatos aceitos (`DD/MM/YYYY`, `DD-MM-YYYY`, `DD/MM/YY`) e o comportamento desejado (ex.: não repetir datas), a regex e a lógica se ajustam imediatamente ao padrão esperado.
3. **Atenção a bugs sutis:** normalizar anos de 2 dígitos ou deduplicar formatos diferentes com `set()` pode falhar — sempre revise e teste a lógica gerada (ex.: o que acontece com datas de `1900` vs `2000`).

## *Task Breaking* (quebra de tarefas)

Quando uma função única começa a acumular responsabilidades e o Copilot erra ou ignora requisitos:
- **Quebre o problema em funções menores e modulares** (ex.: uma função só para extrair datas, outra só para padronizar e deduplicar).
- Código modular, comentado e consistente continua sendo essencial — tanto para humanos quanto para melhorar o contexto fornecido à IA.

## Cuidados adicionais
- **Evite ambiguidade** nos prompts e comentários.
- **Experimente variações** do prompt quando o resultado não vier adequado.
