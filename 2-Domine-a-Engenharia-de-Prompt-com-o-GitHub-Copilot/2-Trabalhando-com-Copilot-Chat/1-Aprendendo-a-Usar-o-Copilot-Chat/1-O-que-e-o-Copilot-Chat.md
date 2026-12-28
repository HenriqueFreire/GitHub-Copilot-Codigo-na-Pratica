# O que é o Copilot Chat?

Resumo da aula com **Pablo Lopes** apresentando o **GitHub Copilot Chat** no VS Code, seus **participantes (`@`)**, **comandos** e as **três interfaces** disponíveis.

## O que é o Copilot Chat

- Vai além do autocompletar *inline*: permite **conversar diretamente com a sua IDE** sobre o código, funcionando como uma "documentação viva" do projeto.
- Consegue atuar com contexto **do arquivo atual**, **do *workspace* inteiro** e até **fora do *workspace*** (incluindo ações diretas na IDE e no terminal).
- Por ser uma ferramenta **estocástica**, a regra permanece: sempre verifique e valide as respostas.

## As 3 interfaces do Copilot Chat no VS Code

| Interface | Como abrir / onde fica | Melhor uso |
|---|---|---|
| **Inline Chat** | `Ctrl+I` direto no editor | Edições e perguntas rápidas no trecho selecionado ou arquivo atual. |
| **Chat View** | Painel lateral do VS Code | Conversas contínuas, geração de projetos, contexto amplo do repositório e uso de agentes/participantes. |
| **Quick Chat** | Janela flutuante rápida no topo | Dúvidas pontuais sem sair do foco do código. |

## Participantes (`@`), variáveis e comandos

- **Participantes / Agentes (`@`):** direcionam a conversa para um contexto ou ação específica — por exemplo, `@workspace` faz o Copilot considerar o código de todo o projeto.
- **Contexto de arquivos:** é possível anexar ou remover arquivos específicos diretamente no prompt do chat.
- **Seleção de modelo e entrada por voz:** permite trocar o modelo usado e até ditar perguntas pelo microfone.
