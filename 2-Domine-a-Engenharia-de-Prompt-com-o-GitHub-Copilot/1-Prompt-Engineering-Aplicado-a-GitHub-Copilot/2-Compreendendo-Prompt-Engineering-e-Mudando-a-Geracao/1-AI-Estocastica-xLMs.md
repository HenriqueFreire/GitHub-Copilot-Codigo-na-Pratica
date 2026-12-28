# AI, Estocástica e xLMs (LLM vs. SLM)

Resumo da aula com **Pablo Lopes** explicando por que modelos de linguagem são **estocásticos** (e podem alucinar) e qual é a diferença entre **LLMs** e **SLMs**.

## Natureza estocástica

- Modelos de linguagem são **modelos matemáticos/probabilísticos**: não são determinísticos como código tradicional — não há garantia absoluta de saída idêntica a cada execução.
- Por isso, **alucinações e erros acontecem**. A regra prática continua sendo: *confie, mas verifique*.

## LLM vs. SLM

| Característica | LLM (*Large Language Model*) | SLM (*Small Language Model*) |
|---|---|---|
| **Escala** | Bilhões a trilhões de parâmetros | Milhões (ou poucos bilhões) de parâmetros |
| **Custo / Velocidade** | Mais pesado e mais caro para operar | Mais rápido e com menor custo operacional |
| **Fine-tuning** | Mais custoso | Mais fácil e viável para especialização (ex.: modelos internos de empresas) |
| **Exemplos** | GPT-4o, Claude, etc. | Modelos menores/especializados para tarefas focadas |

Saber diferenciar LLMs e SLMs ajuda a escolher o modelo mais adequado ( inclusive na seleção de modelos dentro do próprio Copilot) equilibrando custo, velocidade e precisão.
