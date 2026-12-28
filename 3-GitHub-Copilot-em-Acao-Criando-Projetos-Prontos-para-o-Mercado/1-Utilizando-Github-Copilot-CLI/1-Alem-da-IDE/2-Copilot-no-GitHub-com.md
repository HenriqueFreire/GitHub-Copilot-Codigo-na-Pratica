# Copilot no GitHub.com (Web e Mobile)

Resumo da aula com **Pablo Lopes** sobre o uso do **GitHub Copilot diretamente no GitHub.com** (e no app mobile) para explorar repositórios grandes, commits, Issues, Pull Requests e buscas semânticas.

## Por que usar o Copilot no GitHub.com

Projetos de software não são apenas código — envolvem arquitetura, histórico de commits, Issues, Pull Requests, releases e discussões. O **Copilot no GitHub.com** ajuda a navegar e diagnosticar repositórios extensos (como o `facebook/react` ou demos RAG) direto pelo navegador.

## *Skills* disponíveis no Copilot Web

- **Commits e histórico:** consultar o que um commit específico alterou ou quais foram as contribuições recentes de uma pessoa.
- **Issues e Discussions:** resumir discussões longas, entender bugs abertos e identificar temas recorrentes.
- **Pull Requests:** explicar o propósito da PR e quais arquivos foram modificados *(dica: confira sempre a lista completa de arquivos, pois o resumo pode focar apenas em alguns)*.
- **Repository / Semantic Search:** perguntas em linguagem natural sobre o código e localização de arquivos (depende de **indexação semântica** do repositório).
- **Releases, Actions, Security e Support Search:** apoio em consultas sobre plataforma e documentação do GitHub.
- **Web Search (via Bing):** disponível em planos organizacionais/compatíveis.

## Fluxos práticos demonstrados

1. **Entender um repositório rapidamente:** anexar o repositório como contexto e perguntar *"o que esse projeto faz?"* ou localizar onde alterar um título/configuração (`index.html` → `.tsx` → arquivos de tradução `i18n`).
2. **Analisar Issues e PRs em repositórios grandes:** abrir uma Issue/PR e pedir resumo técnico e explicação de termos desconhecidos.
3. **Gerar ou melhorar READMEs** e trabalhar com diagramas (como **Mermaid**).
4. **Indexação semântica e extensões:** indexar o repositório para buscas melhores e conectar extensões do GitHub Marketplace (ex.: Docker, Stack Overflow, entre outras).
5. **App mobile do GitHub:** versão mais enxuta e rápida para dúvidas gerais e perguntas pontuais sobre projetos no celular.

## Boas práticas e limites
- Para perguntas abertas e resumos conceituais, o desempenho é excelente; para listas exaustivas de arquivos modificados ou saltos complexos entre arquivos, **sempre faça *cross-check* no próprio repositório**.
