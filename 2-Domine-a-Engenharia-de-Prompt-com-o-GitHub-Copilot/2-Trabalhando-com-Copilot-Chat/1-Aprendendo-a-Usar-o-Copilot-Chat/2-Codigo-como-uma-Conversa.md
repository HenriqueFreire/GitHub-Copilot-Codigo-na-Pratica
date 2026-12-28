# Código como uma Conversa (Copilot Chat na Prática)

Resumo prático do uso de **participantes (`@`)**, **comandos (`/`)** e **variáveis (`#`)** no GitHub Copilot Chat do VS Code.

## Analogia rápida dos prefixos

| Prefixo | Papel | Exemplos |
|---|---|---|
| **`@` (Participante / Contexto)** | Define com *quem* ou *sobre qual escopo* você conversa | `@workspace`, `@terminal`, `@vscode`, `@github` |
| **`/` (Comando / Função)** | Ação específica executada pelo Copilot | `/help`, `/explain`, `/fix`, `/tests`, `/new`, `/clear` |
| **`#` (Variável / Referência)** | Anexa um recurso específico como contexto | `#file`, `#selection`, `#codebase`, `#terminalLastCommand`, `#sym` |

## Fluxos demonstrados na prática

1. **Explorar um projeto grande (`@workspace /explain`):**
   - Selecionar um trecho de código (ex.: uma API) e pedir explicação detalhada — incluindo códigos de status HTTP e tratamento de erros — ou traduzir explicações para português.
2. **Criar um projeto do zero (`@workspace /new`):**
   - Gera a estrutura completa de pastas, arquivos de backend (Flask), front-end (HTML/CSS/JS) e testes, com botão **Create Workspace**.
   - **Revisão obrigatória:** mesmo após gerar o projeto, houve erro de compatibilidade de pacote (`werkzeug`/`flask`) ao rodar localmente — resolver dependências e revisar versões continua sendo tarefa de quem desenvolve.
3. **Explicar erros de terminal (`@terminal /explain`):**
   - Útil para diagnosticar falhas de comando, build ou deploy sem sair do editor.
4. **Gerar testes unitários (`/tests`):**
   - Cria casos de teste (ex.: `pytest`) para o arquivo em contexto, sempre exigindo revisão e execução real.
5. **Relacionar múltiplos arquivos (`#file`):**
   - Referenciar explicitamente dois ou mais arquivos (ex.: `#file:api.ts` e `#file:app.py`) para entender dependências e integrações entre eles.
6. **Gerenciamento do histórico de conversas:**
   - Renomear, exportar, excluir ou abrir novos chats separados por assunto para manter o contexto limpo.
