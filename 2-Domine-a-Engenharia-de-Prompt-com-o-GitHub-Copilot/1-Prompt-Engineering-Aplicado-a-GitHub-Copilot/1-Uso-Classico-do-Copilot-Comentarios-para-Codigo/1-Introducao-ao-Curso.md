# Introdução ao Curso — Prompt Engineering Aplicado a GitHub Copilot

Resumo da aula introdutória com **Pablo Lopes** sobre o papel da **engenharia de prompt** no uso realista do GitHub Copilot e demais ferramentas de IA generativa.

## Os dois extremos a evitar

- **Extremo 1 ("quero que ele faça tudo"):** o Copilot é um assistente (*copiloto*), não um programador autômato. Sempre é preciso saber a hora de parar de pedir e passar a revisar ou programar.
- **Extremo 2 ("isso é completamente inútil"):** muitas vezes o baixo retorno vem de falta de contexto/prompt inadequado ou de não encaixar a ferramenta nas partes certas do fluxo de trabalho.

## Onde o Copilot tende a agregar mais valor

- **Automatizar tarefas repetitivas ou que você não gosta** (ex.: testes unitários, documentação de funções, *boilerplate* e protótipos).
- **Apoio pontual (*pair programming*)** para tirar dúvidas, explorar alternativas e gerar funções individuais.
- Testar no **seu próprio *workflow***: avaliar empiricamente em quais áreas (front-end, back-end, testes, docs) a ferramenta realmente gera ganho.

## Pré-requisitos e alternativas

- **IDE:** VS Code (ou qualquer outra IDE compatível com Copilot, como JetBrains).
- **Acesso à IA:** GitHub Copilot (trial ou assinatura) ou alternativas como ChatGPT, Hugging Face (com modelos abertos como Llama, Falcon etc.) ou serviços de nuvem (Azure, AWS, GCP).
- **Privacidade:** lembrar que chats públicos podem usar dados para treinamento; em código sensível, priorizar configurações de privacidade (desativar *snippets* no plano Individual ou usar Copilot Business/Enterprise / serviços de nuvem privados).

## Conteúdo programático do curso
- Fundamentos de **Prompt Engineering** (incluindo *task breaking*).
- **Aplicação prática** de Prompt Engineering no Copilot.
- **Copilot via comentários** e **Copilot *inline***.
