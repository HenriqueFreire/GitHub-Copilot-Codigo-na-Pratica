# Copilot em CLIs (`gh copilot`)

Resumo prático da aula com **Pablo Lopes** sobre o uso do **GitHub Copilot na linha de comando** via extensão do **GitHub CLI (`gh`)**.

## Instalação e autenticação

```bash
gh auth login
gh extension install github/gh-copilot
```

Para atualizar a extensão:
```bash
gh extension upgrade gh-copilot
```

## As 2 funções principais

### 1. `gh copilot explain`
Explica o que um comando faz e quais flags ele usa — útil especialmente para comandos Linux, Docker e Git encontrados em repositórios.
```bash
gh copilot explain "sudo apt update"
gh copilot explain "rm -rf /"
```
- **Limitação (*over-filter*):** comandos potencialmente perigosos podem acionar filtros de segurança ou gerar respostas incompletas; em casos críticos, sempre confirme na documentação oficial ou em referências como `man` / Stack Overflow.

### 2. `gh copilot suggest`
Sugere comandos a partir de uma descrição em linguagem natural e oferece opções interativas (explicar o comando, revisar, copiar ou executar).
```bash
gh copilot suggest "undo the last commit"
```
- Útil especialmente para comandos **Git** (`git revert HEAD`, `git reset --hard`) e rotinas rápidas do dia a dia.

## Aliases e configurações (`gh copilot alias` / `config`)

- É possível configurar **aliases** curtos para agilizar o uso no shell:
  - `ghcs` → `gh copilot suggest`
  - `ghce` → `gh copilot explain`
- Em `gh copilot config`, é possível ajustar preferências como confirmação de execução e *opt-out* de telemetria/analytics.
