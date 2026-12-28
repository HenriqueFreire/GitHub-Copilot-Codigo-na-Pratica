# Configurações do GitHub Copilot

Resumo das principais configurações do **GitHub Copilot** no **VS Code** e no painel do **GitHub**, com foco em controle de sugestões, linguagens, privacidade e contas.

## 1. Habilitar e desabilitar rapidamente

- **Na aba Extensions:** é possível desabilitar globalmente ou apenas para o *workspace* atual (`Disable` / `Enable`).
- **Pelo ícone na barra inferior (status do Copilot):** menu rápido que indica o estado de conexão e permite ligar/desligar sugestões de autocompletar (*completions*) com um clique.

## 2. Habilitar / desabilitar por linguagem (`settings.json`)

Em `Preferences → Settings` (ou editando diretamente o `settings.json`), é possível controlar o Copilot por linguagem:

```json
"github.copilot.enable": {
  "*": true,
  "plaintext": false,
  "python": false
}
```
- O curinga `"*"` define o padrão geral.
- Linguagens específicas podem ser desativadas com `false` ou reativadas com `true`.

## 3. Sugestões *inline*, chat e idioma

Nas configurações da extensão no VS Code:
- **Inline suggestions:** ativar/desativar sugestões em linha conforme digita.
- **Local do chat (`chat location`):** definir se abre como painel lateral ou *quick chat* no topo.
- **Locale override:** forçar o idioma de resposta do Copilot (ex.: português ou inglês).
- **Follow-up suggestions:** configurar sugestões de próximas perguntas no chat (primeira mensagem, sempre ou nunca).
- **Instruction files e CodeLens:** habilitar/desabilitar arquivos de instruções e gatilhos rápidos de ação.

## 4. Privacidade, código público e contas no GitHub

Em **GitHub → Settings → Copilot / Applications**:
- **Suggestions matching public code:** permitir ou bloquear (*Block*) sugestões que correspondam exatamente a código público.
- **Allow GitHub to use my code snippets for product improvements:** pode ser desabilitado no plano Individual (nos planos Business/Enterprise o código já não é usado para treinamento).
- **Troca de conta:** gerenciar autorizações em `Applications → Authorized OAuth Apps / GitHub Apps` ou usar *Sign out* / *Account preferences* no VS Code para alternar entre conta pessoal e corporativa.
