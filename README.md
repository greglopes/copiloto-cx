# Copiloto CX — Planejamento de um Produto Digital com IA

> Trabalho da disciplina **Fundamentos de Gestão de Projetos** — *Do Problema ao Produto: Planejamento de um Produto Digital com IA, MVP e Roadmap*.

**Copiloto CX** é um assistente com IA Generativa que permite ao time de atendimento "conversar" com seus dados (tickets, chats e e-mails), recebendo respostas com evidências e planos de ação em minutos.

> **"Pergunte em português. Receba a resposta com evidências e um plano de ação — em minutos, não em semanas."**

---

## 🔗 Links dos entregáveis

| Entregável | Ferramenta | Link |
|---|---|---|
| Canvas de Visão de Produto (Lean Canvas) | FigJam | https://www.figma.com/board/qRdb61VGZgBdqMamnNHGLM (seção "Lean Canvas") |
| Roadmap visual | FigJam | https://www.figma.com/board/qRdb61VGZgBdqMamnNHGLM (seção "Roadmap") |
| Backlog do MVP (prioridade + critérios de aceitação) | Trello | https://trello.com/b/7cTmmpaw/copiloto-cx-backlog-do-mvp |
| Matriz de Riscos | Google Sheets | https://docs.google.com/spreadsheets/d/1PRSaScLN8vAS3tDZAMEbS4_WblgRbpHWTpoktnoe4JY/edit?usp=sharing |
| Repositório com todos os arquivos | GitHub | https://github.com/greglopes/copiloto-cx |
| Vídeo Pitch (até 4 min) | YouTube (não listado) | _[inserir link]_ |

Todas as ferramentas usadas são gratuitas (custo zero).

---

## 📁 Estrutura do repositório

```
copiloto-cx/
├── README.md                     ← você está aqui
├── Copiloto-CX-Documento-Teorico.pdf ← documento teórico em PDF (com anexos: links, prints e MVP)
├── docs/
│   ├── 01-documento-teorico.md   ← Parte Teórica completa (1.1 a 1.6)
│   ├── 02-lean-canvas.md         ← conteúdo do Canvas de Visão de Produto
│   ├── 03-documento-mvp.md       ← funcionalidades, prioridade e critérios de aceitação
│   ├── 04-roadmap.md             ← roadmap em 3 fases (Agora / Próximo / Depois)
│   ├── 05-matriz-de-riscos.md    ← matriz de riscos com mapa de calor
│   ├── matriz-de-riscos.csv      ← mesma matriz para importar em planilhas
│   └── 06-roteiro-video.md       ← roteiro cronometrado do pitch
└── prints/                       ← capturas de tela de todos os artefatos
```

---

## 🧭 A lógica do planejamento

O planejamento foi construído como uma **cadeia de decisões**, em que cada artefato responde a uma pergunta e alimenta o seguinte:

1. **Qual problema e para quem?** → **Lean Canvas** e **Visão de Produto**
   O time de CX analisa menos de 5% das interações e leva dias para gerar relatórios. A proposta de valor nasce dessa dor.

2. **Qual o menor produto que prova o valor?** → **Documento de MVP**
   Definimos uma hipótese mensurável e escolhemos só as funcionalidades que a testam. A priorização combina **MoSCoW** com notas de **Valor × Viabilidade**: entra o que tem alto valor e é viável agora; o que é valioso mas difícil (ex.: integração via API) vai para depois.

3. **Como o produto evolui?** → **Roadmap Agora / Próximo / Depois**
   Três fases com objetivo, entregáveis e **métrica de saída**. Quanto mais distante a fase, menos detalhada — porque a incerteza é maior.

4. **Como o projeto é conduzido?** → **Ciclo de vida híbrido**
   Fases macro com **pontos de decisão (phase gates)**, como recomenda o PMI, e **sprints de 2 semanas** dentro de cada fase, como no Scrum. Descoberta → Validação → Entrega → Evolução, com critérios objetivos para avançar.

5. **O que pode dar errado?** → **Matriz de Riscos** e **Gestão de IA**
   Oito riscos classificados por probabilidade × impacto, com estratégia PMI, mitigação, gatilho, contingência e responsável. Os riscos de IA (alucinação, LGPD, *prompt injection*, viés) têm tratamento específico.

**Princípio que guia tudo:** reduzir primeiro o **risco de mercado** (o produto é útil?) e o **risco técnico** (a IA é confiável?) com o menor investimento possível, antes de escalar.

---

## 📖 Como interpretar cada artefato

### Lean Canvas
Leia na ordem numerada: **Problema → Segmento → Proposta de Valor → Solução → Canais → Receitas → Custos → Métricas → Vantagem**. Os blocos da esquerda descrevem o produto; os da direita, o mercado; os de baixo, a viabilidade do negócio.

### Backlog do MVP (Trello)
- **Colunas:** Must / Should / Could / Won't (MoSCoW).
- **Cada cartão** é uma funcionalidade com história de usuário, critérios de aceitação (formato *Dado / Quando / Então*) e etiquetas de Valor, Viabilidade e Sprint.

### Roadmap (FigJam)
- **Verde = Agora**, **Amarelo = Próximo**, **Azul = Depois**.
- O rodapé de cada coluna mostra a **métrica de saída**: a fase seguinte só começa quando ela é atingida.
- A faixa inferior mostra o **ciclo de vida** e os *phase gates*.

### Matriz de Riscos (Google Sheets)
- **Exposição = Probabilidade × Impacto** (escala 1–5).
- 🔴 15–25 Alta · 🟡 8–12 Média · 🟢 1–6 Baixa.
- As colunas **Gatilho** e **Contingência** mostram quando e como agir se o risco acontecer.

---

## 🛠️ Ferramentas utilizadas (todas gratuitas)

| Ferramenta | Uso |
|---|---|
| FigJam (plano gratuito) | Lean Canvas e roadmap visual |
| Trello (plano gratuito) | Backlog do MVP |
| Google Sheets | Matriz de riscos |
| GitHub | Repositório com documentos e README |
| OBS Studio / Loom (grátis) | Gravação do vídeo |
| YouTube | Hospedagem do vídeo (não listado) |

---

## 📚 Referências

- PMI. *Guia PMBOK®*, 7ª ed., 2021 — https://www.pmi.org
- Schwaber, K.; Sutherland, J. *The Scrum Guide*, 2020 — https://scrumguides.org
- Maurya, A. *Running Lean* (Lean Canvas)
- Ries, E. *A Startup Enxuta* (MVP)
- Lei nº 13.709/2018 — LGPD
