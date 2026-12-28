# Nada em Software é Milagre (Retrospectiva Histórica)

Resumo da aula com **Pablo Lopes** (Cloud Advocate na Microsoft) contextualizando a evolução histórica que levou à IA generativa e ao **GitHub Copilot** — combatendo o *Magic Thinking* (pensamento mágico) com visão de engenharia.

## Por que entender o contexto histórico

Antes de usar uma ferramenta de IA no dia a dia, é preciso saber **o que ela é, como funciona e onde se encaixa**, evitando cair apenas no *hype* e em buzzwords.

## Do mundo pré-Transformer ao Transformer

- **NLP pré-Transformer:** o processamento de linguagem natural (*Natural Language Processing*) exigia modelos específicos e complexos (*many-to-many*), com dificuldade para gerar textos longos mantendo contexto e coerência.
- **2017 — *Attention Is All You Need*:** pesquisadores do Google publicaram o artigo introduzindo o **mecanismo de atenção** e a arquitetura **Transformer** (**Encoder** + **Decoder**), permitindo que um modelo relacione palavras e referências distantes dentro de um texto.

## Evolução dos modelos GPT

- **GPT (*Generative Pre-trained Transformer*):** variação da arquitetura Transformer pré-treinada em grandes volumes de texto, composta por milhões/bilhões de **parâmetros** (pesos/*weights* e vieses/*biases* das redes neurais).
- **GPT-1 → GPT-2 → GPT-3:** salto exponencial na escala de parâmetros e dados de treinamento.
  - GPT-1 e GPT-2 tinham dificuldade de consistência e lógica entre parágrafos.
  - **GPT-3 (2020):** surpreendeu ao conseguir gerar funções básicas de código mesmo sem ter sido originalmente treinado para isso.
- **GPT-3.5 / GPT-4** e outros modelos (ex.: Meta Llama, Claude) consolidaram o uso amplo de LLMs.

## Do Codex ao GitHub Copilot

1. **Codex:** modelo ajustado (*fine-tuned*) especificamente para geração de código.
2. **GitHub Copilot (junho de 2021):** parceria Microsoft + GitHub + OpenAI — uma das primeiras ferramentas de IA generativa de grande adoção voltada a desenvolvedores.
3. **GitHub Copilot Chat:** evolução que permite conversar diretamente com o código e o contexto do projeto dentro da IDE.

## Combate ao *Magic Thinking*

- O que hoje parece "mágica" tende a virar ferramenta comum com o tempo (como aconteceu com biometria, dashboards e previsão de trânsito).
- **Conclusão:** menos pensamento mágico e mais engenharia — entender limites, contexto e onde a IA realmente gera valor.
