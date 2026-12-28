# Hora de Controlar essas Gerações

Resumo da aula final do curso **Prompt Engineering Aplicado a GitHub Copilot**, focando em como **controlar, comparar, aceitar parcialmente e otimizar** sugestões do Copilot *inline* no VS Code.

## Controles práticos no Copilot *inline*

- **Review / Edit (`Ctrl+I`) com seleção de modelo:** ao pedir uma alteração, é possível trocar o modelo (ex.: `o1-mini`, `GPT-4o`) conforme a tarefa.
- **Visualização de *diff* (`Changes`):** antes de aceitar uma edição inline, compare exatamente o que foi removido e adicionado (semelhante a um `git diff`) e descarte se a saída não fizer sentido.
- **Aceite palavra por palavra / linha por linha:** em vez de aceitar o bloco inteiro com `Tab`, use os controles da barra de sugestão (`Accept Word` / `Accept Line`) para manter controle fino sobre o código.
- **Navegação entre alternativas:** quando houver mais de uma sugestão, alterne com as setas ou abra o **Completions Panel** para comparar todas as opções disponíveis.

## Otimização e análise crítica de algoritmos

- Exemplo prático com **verificação de número primo (`is_prime`)**:
  - A primeira geração percorria todos os números até `n` (complexidade ruim).
  - Ao pedir *"otimize essa função"* via `Ctrl+I`, o Copilot aplicou a otimização clássica de iterar apenas até **`sqrt(n) + 1`** (reduzindo significativamente o tempo de execução para números grandes).

## Inline vs. Copilot Chat

- **Copilot *inline* (`Ctrl+I` + comentários):** ideal para edições em pequena escala, funções isoladas e ajustes rápidos direto no arquivo.
- **Copilot Chat:** ideal para *codebases* maiores e perguntas que exigem contexto amplo de múltiplos arquivos do projeto.
