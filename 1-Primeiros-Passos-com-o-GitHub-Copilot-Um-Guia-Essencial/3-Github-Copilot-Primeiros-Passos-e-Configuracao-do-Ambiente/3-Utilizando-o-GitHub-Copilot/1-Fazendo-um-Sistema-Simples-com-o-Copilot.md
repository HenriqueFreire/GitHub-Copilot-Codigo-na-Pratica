# Fazendo um Sistema Simples com o Copilot

Resumo prático da construção de uma microaplicação web (**DIO Cars** — loja de carros usados) usando **Flask + HTML/CSS + JavaScript** com apoio do **GitHub Copilot** no VS Code.

## Fluxo demonstrado na prática

1. **Geração de template HTML com chat embutido (`Ctrl+I`):**
   - Criação de uma página HTML com título da loja, CSS básico e tabela de carros preparada para receber dados via Jinja2/Flask (`{% for car in cars %}`).
   - **Lição importante:** a primeira tentativa falhou/não gerou o esperado — o Copilot é estocástico e exige prompts claros + revisão humana constante.
2. **Protótipo rápido com dados estáticos:**
   - Geração de uma tabela de exemplo (Corolla, Cruze etc.) via comentário para validar a interface antes de conectar o backend Flask.
3. **Adição de interatividade com JavaScript (`static/car_sales.js`):**
   - Adição de botões de compra na tabela e script para capturar cliques (`addEventListener`) e exibir um `alert()` com o modelo do carro usando `getAttribute`.
   - **Referência a código público:** o Copilot ocasionalmente alerta sobre semelhança com código público em padrões comuns (falsos positivos) — vale sempre revisar o contexto.
4. **Conexão com o backend Flask (`render_template`):**
   - Uso do **Copilot Chat** para relembrar como passar uma lista de carros para o template HTML preservando a estrutura da tabela.
   - **Correção manual de bugs gerados pela IA:** a sugestão usou a chave `make` em vez de `brand` e omitiu `price` — reforçando que quem desenvolve precisa ler, testar e ajustar o código.

## Principais aprendizados

- O Copilot é muito útil para **templates, código repetitivo e destravar dúvidas rápidas**.
- Para código simples, nem sempre é muito mais rápido que um autocomplete tradicional; em tarefas mais complexas com contexto, o ganho é maior — mas **sempre exige revisão**.
- Documentação oficial, W3Schools, Stack Overflow e livros continuam indispensáveis no fluxo de desenvolvimento.
