# Copilot Inline: Transforme Código já Existente!

Resumo prático do uso do **Copilot Inline** (`Ctrl+I` no VS Code e ações rápidas no código) para revisar, documentar, testar e refatorar código existente.

## Principais recursos demonstrados

1. **Revisão de código (Code Review via ícone de estrelas / ações rápidas):**
   - Analisa um trecho selecionado e sugere melhorias, correções e docstrings diretamente no editor (com opção de aceitar ou descartar).
2. **Documentação (`/doc` ou comentários):**
   - `Ctrl+I` com instruções como *"documente este código"* (ou comando `/doc`) gera docstrings e explicações contextualizadas.
   - O Copilot também sugere continuações automáticas ao escrever comentários sobre blocos de código.
3. **Geração de testes unitários:**
   - Usando `Ctrl+I` em um arquivo de teste (ex.: `test_quiz.py`), é possível pedir testes com `unittest`/`pytest` (incluindo *mocks* para `input()`).
   - **Dica:** é possível alternar o modelo usado no chat inline quando uma tentativa não gerar uma boa resposta.
   - **Alerta:** testes gerados por IA também podem conter erros — sempre execute e revise cada caso de teste.
4. **Refatoração e extração de funções:**
   - Reescrever blocos (ex.: dar mais granularidade ao feedback do quiz) e usar refatorações da própria IDE (*Extract Method*) para evitar funções grandes e código macarrônico.
   - Nem sempre a sugestão melhora a concisão ou indentação — revise antes de aceitar.

## Instruções personalizadas (`copilot-instructions.md`)

- É possível configurar **instruções personalizadas** no repositório (em Markdown) definindo padrões de código, linter, estilo e convenções da equipe para que o Copilot siga automaticamente nas respostas.
