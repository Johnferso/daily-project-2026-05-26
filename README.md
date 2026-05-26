# Agente Local / Local Agent

Mini-agente JS que roda 100% no navegador, demonstrando o conceito de loop **ReAct** (Reasoning + Acting) com ferramentas mockadas.

A tiny JS agent running 100% in the browser, showcasing the **ReAct** loop (Reasoning + Acting) concept with mocked tools.

---

## Português

### Sobre
- Recebe um objetivo do usuário em linguagem natural.
- Simula passos de **planejamento → ação → observação** numa timeline em tempo real.
- Ferramentas falsas: `calculadora`, `buscar`, `escreverArquivo`.
- Sem dependências externas, sem chamadas de rede, sem LLM.
- Bilíngue PT/EN com toggle.

### Como usar
1. Abra `index.html` direto no navegador (duplo-clique).
2. Digite um objetivo (ex.: `Calcule 25 * 4 e busque informações sobre Marte`).
3. Clique em **Executar Agente** e veja a timeline preencher passo a passo.
4. Use o botão **EN** para trocar para inglês.

### Recursos
- Detecção automática de operações matemáticas, buscas e escrita de arquivos.
- Timeline colorida por tipo de passo (pensamento, ação, observação, resposta final).
- Sandbox de cálculo seguro (regex só aceita números e operadores).
- Botões de exemplo prontos para clicar.

---

## English

### About
- Accepts a goal in natural language from the user.
- Simulates **plan → act → observe** steps in a live timeline.
- Mocked tools: `calculator`, `search`, `writeFile`.
- No external deps, no network calls, no LLM.
- Bilingual PT/EN toggle.

### How to use
1. Open `index.html` in any modern browser (double-click).
2. Type a goal (e.g., `Calculate 25 * 4 and search for info about Mars`).
3. Click **Run Agent** and watch the timeline fill up step by step.
4. Use the **PT** button to switch back to Portuguese.

### Features
- Auto-detection of math operations, searches and file writes.
- Color-coded timeline (thought / action / observation / final).
- Safe calculation sandbox (regex limits expressions to digits + operators).
- Quick-pick example buttons.

---

## Stack
- Pure HTML + CSS + JS (single file)
- No build step, no dependencies
- Tested with **jsdom** (18 asserts passing)

## License
MIT © 2026 Jonathan Ferreira Soares
