# Aplicando Prompt Engineering (Quiz de Capitais em Python)

Resumo prático da construção de um **quiz de capitais no terminal** em Python, combinando várias técnicas de **Prompt Engineering** com o **GitHub Copilot** e evidenciando seus pontos fortes e limites reais.

## Estrutura do quiz construído

1. **Dados de teste gerados pela IA:** lista de dicionários com perguntas, opções e resposta correta (capitais do Brasil, Japão, Argentina, Austrália e Canadá).
2. **`show_question()`:** exibe a pergunta, valida a entrada do usuário e retorna a resposta.
3. **`check_answer()`:** compara a resposta com o gabarito (separada para facilitar testes unitários futuros).
4. **Sistema de feedback por porcentagem:** faixas de 0–30%, intermediária e bom desempenho (evitando fixar um número absoluto de perguntas).
5. **Timeout com `threading`:** limite de tempo por pergunta usando `Thread` + `start()` + `join(timeout=...)`.

## Lições práticas e limites observados

- **Aproveitamento de contexto:** o Copilot entende variáveis, dicionários e funções já definidas no arquivo para sugerir prints, loops e chamadas coerentes.
- **Perigo do "Tab, Tab, Tab":**
  - Chamada duplicada de `show_question()` exigiu debug manual.
  - Em `threading`, um prompt grande demais fez o Copilot sugerir `Timer` e gerar artefatos incorretos, exigindo reescrever a estrutura com `Thread` e validar o fluxo.
- **Testes unitários são indispensáveis:** escrever testes ajuda a capturar rapidamente regressões e suposições erradas geradas pela IA.
- **Evite prompts gigantes:** seguir *Task Breaking* mantém o contexto limpo e facilita a revisão.
