# Copiloto CX — Documento Teórico

**Trabalho:** Do Problema ao Produto: Planejamento de um Produto Digital com IA, MVP e Roadmap
**Disciplina:** Fundamentos de Gestão de Projetos
**Papel assumido:** Product Manager / Project Manager de um *startup studio*

---

## Contexto do problema

O cliente tem um time interno de Atendimento/CX que recebe um volume enorme de interações (tickets, chats e e-mails). Hoje a análise é manual e por amostragem: os analistas leem uma pequena parte das conversas, montam planilhas e entregam relatórios dias ou semanas depois. Com isso:

- temas críticos (ex.: falha em pagamento, bug após atualização) são descobertos tarde;
- a priorização é baseada em percepção e "quem grita mais alto", não em evidência;
- não existe um caminho rápido entre **identificar** um problema e **agir** sobre ele.

A pergunta do desafio é: *como estruturar uma solução digital com IA que seja viável de desenvolver rapidamente, mitigando riscos técnicos e de mercado?*

---

## 1.1 Visão de Produto

### Descrição do produto

O **Copiloto CX** é um assistente conversacional com IA Generativa que permite ao time de atendimento **"conversar" com seus próprios dados**. O gestor faz perguntas em português — por exemplo, *"quais foram os 3 maiores motivos de reclamação este mês e o que devemos fazer?"* — e recebe uma resposta objetiva, **com os tickets de origem citados como evidência** e um **plano de ação sugerido**.

Além do chat, o produto gera automaticamente um **Briefing Executivo semanal** com os principais temas, variações em relação à semana anterior, exemplos reais e recomendações.

Tecnicamente, o produto usa a abordagem **RAG (Retrieval-Augmented Generation)**: as interações são anonimizadas, classificadas e indexadas; quando o usuário pergunta, o sistema busca os trechos mais relevantes e só então o modelo de linguagem redige a resposta, sempre apontando a fonte. Isso reduz o risco de a IA "inventar" informações.

### Declaração de visão

> **Para** gestores e analistas de Atendimento/CX **que** precisam entender e priorizar milhares de interações de clientes, **o Copiloto CX é** um assistente com IA Generativa **que** transforma tickets, chats e e-mails em respostas, prioridades e planos de ação em minutos. **Diferente de** relatórios manuais e dashboards de BI estáticos, **nosso produto** responde a perguntas em linguagem natural, cobre 100% das interações e mostra as evidências de cada conclusão.

### Público-alvo

| Segmento | Quem é | O que precisa |
|---|---|---|
| **Primário** | Gerente / Head de Atendimento e CX | Saber rapidamente o que está doendo nos clientes e o que priorizar |
| **Secundário** | Analistas de Qualidade e Supervisores | Investigar temas sem ler milhares de conversas |
| **Consumidores do insight** | Product Managers, Engenharia, Diretoria | Receber problemas priorizados e com evidência para decidir |

**Persona principal — Mariana, Gerente de CX (38 anos):** lidera 60 atendentes, recebe cerca de 40 mil interações por mês e passa as sextas-feiras montando um relatório em planilha. Sua maior dor: *"quando eu descubro um problema grave, o cliente já cancelou."*

### Problema atendido

1. **Volume impossível de analisar manualmente** — menos de 5% das interações são lidas.
2. **Demora** — insights chegam em dias ou semanas.
3. **Falta de priorização** — não há critério objetivo para saber o que é mais crítico.
4. **Insight sem ação** — mesmo quando o problema é identificado, não há plano de ação estruturado.

### Proposta de valor

> **"Pergunte em português. Receba a resposta com evidências e um plano de ação — em minutos, não em semanas."**

Sustentada por três pilares:

- **Rapidez:** tempo até o insight cai de dias para menos de 10 minutos.
- **Confiança:** toda resposta mostra os tickets que a sustentam; se não há evidência, o Copiloto diz que não sabe.
- **Ação:** cada tema relevante vem acompanhado de um plano de ação sugerido, editável pelo gestor.

### Métricas de sucesso

| Tipo | Métrica | Meta (piloto) |
|---|---|---|
| **North Star** | Planos de ação aprovados por semana | ≥ 3 por time |
| Eficiência | Tempo até o insight | de ~5 dias para < 10 min |
| Qualidade | Respostas avaliadas como úteis (👍) | ≥ 75% |
| Confiabilidade | Respostas com citação correta da fonte | ≥ 90% |
| Adoção | Usuários ativos semanais / usuários do piloto | ≥ 60% |
| Cobertura | Interações analisadas | 100% (vs. < 5% hoje) |

---

## 1.2 Definição do MVP

### Hipótese que o MVP precisa validar

> *Se gestores de CX puderem fazer perguntas aos seus dados de atendimento e receber respostas com evidências, eles reduzirão o tempo de análise em pelo menos 80% e aprovarão ao menos 3 planos de ação por semana.*

O MVP é o **menor produto capaz de testar essa hipótese com usuários reais**, usando dados reais, em um único time piloto.

### Funcionalidades essenciais

| ID | Funcionalidade | Prioridade (MoSCoW) |
|---|---|---|
| F1 | Importação de dados por arquivo CSV exportado do helpdesk (tickets, chats, e-mails) | Must |
| F2 | Anonimização automática de dados pessoais (nome, CPF, e-mail, telefone) antes de qualquer processamento por IA | Must |
| F3 | Classificação automática por tema e sentimento | Must |
| F4 | Chat de perguntas em linguagem natural com respostas que citam os tickets de origem | Must |
| F5 | Briefing Executivo semanal (top 5 temas, variação, exemplos e plano de ação sugerido) | Must |
| F6 | Avaliação das respostas (👍/👎 + comentário) | Must |
| F7 | Login com e-mail corporativo e controle de acesso por perfil | Must |
| F8 | Plano de ação editável e exportável (PDF) | Should |
| F9 | Alerta de pico de um tema por e-mail | Could |
| — | Integração em tempo real via API, Slack/Teams, previsão de churn, múltiplos idiomas | Won't (fica para o roadmap) |

O detalhamento com histórias de usuário e critérios de aceitação está no **Documento de MVP** (`03-documento-mvp.md`).

### Justificativa da priorização (valor × viabilidade)

A priorização combinou **MoSCoW** com uma pontuação de **Valor** (impacto na hipótese) e **Viabilidade** (esforço e risco técnico), de 1 a 5:

| ID | Valor | Viabilidade | Por que entra (ou não) no MVP |
|---|---|---|---|
| F1 | 4 | 5 | CSV evita depender de integrações complexas; todo helpdesk exporta CSV |
| F2 | 5 | 4 | Sem anonimização o projeto não passa pelo jurídico (LGPD) — é pré-requisito |
| F3 | 4 | 4 | Base para o chat e para o briefing; tecnologia madura |
| F4 | 5 | 3 | É o coração da proposta de valor; viabilidade média, por isso entra com escopo restrito a 1 fonte de dados |
| F5 | 5 | 4 | Entrega valor mesmo para quem não usa o chat (diretoria) |
| F6 | 4 | 5 | Barato e essencial para medir qualidade e melhorar o modelo |
| F7 | 3 | 5 | Segurança mínima obrigatória |
| F8 | 4 | 4 | Fecha o ciclo "insight → ação", mas o piloto funciona sem exportar |
| F9 | 3 | 3 | Útil, mas não testa a hipótese principal |
| API em tempo real | 4 | 2 | Alto esforço e dependência de terceiros — adiado para a Fase 2 |

**Lógica:** entra no MVP o que tem **alto valor para a hipótese** e **alta ou média viabilidade**. Itens de alto valor e baixa viabilidade foram adiados para fases seguintes, quando o valor já estiver comprovado.

---

## 1.3 Roadmap do Produto

O roadmap segue o formato **Agora / Próximo / Depois (Now / Next / Later)**, que comunica intenção e prioridade sem prometer datas rígidas para o que ainda é incerto. Cada fase tem um objetivo de negócio e uma métrica de saída.

| | **Fase 1 — AGORA** | **Fase 2 — PRÓXIMO** | **Fase 3 — DEPOIS** |
|---|---|---|---|
| **Tema** | "Pergunte aos seus dados" | "Do insight à ação" | "Copiloto proativo" |
| **Período estimado** | Meses 1 a 3 | Meses 4 a 6 | Meses 7 a 12 |
| **Objetivo** | Validar que o produto gera insights úteis e confiáveis para 1 time piloto | Integrar o Copiloto ao dia a dia e acompanhar a execução dos planos | Antecipar problemas e escalar para outras áreas |
| **Entregáveis** | Descoberta com usuários; prova de conceito com dados históricos; MVP (F1–F8); piloto com 10 usuários | Integração via API com o helpdesk; alertas de pico; bot no Slack/Teams; planos de ação com responsável e prazo; painel de tendências | Recomendações proativas; previsão de risco de cancelamento (churn); múltiplos times e idiomas; integração com Jira; painel de ROI |
| **Métrica de saída** | ≥ 75% respostas úteis e ≥ 3 planos aprovados/semana | ≥ 60% dos planos de ação concluídos no prazo | Redução mensurável de reclamações recorrentes e de cancelamentos |

Detalhes e o roadmap visual estão em `04-roadmap.md` e no quadro do FigJam.

---

## 1.4 Ciclo de Vida da Aplicação

O projeto usa um **ciclo de vida híbrido**, como descrito no PMBOK 7: as **fases macro** são sequenciais e terminam em **pontos de decisão (*phase gates*)**, enquanto o trabalho **dentro** de cada fase é adaptativo, em **sprints de 2 semanas** (Scrum Guide 2020), com entrega incremental e revisão frequente.

```
DESCOBERTA ──gate 1──▶ VALIDAÇÃO ──gate 2──▶ ENTREGA ──gate 3──▶ EVOLUÇÃO ⟲
 (sem. 1–3)            (sem. 4–5)            (sem. 6–12)          (contínua)
```

### Fase 1 — Descoberta (semanas 1 a 3)

- **Objetivo:** entender profundamente o problema e os usuários.
- **Atividades:** entrevistas com gestores e analistas, análise do processo atual, levantamento das fontes de dados, alinhamento com jurídico/LGPD, Lean Canvas.
- **Saídas:** personas, mapa de dores, hipótese do MVP, backlog inicial priorizado.
- **Critérios para avançar (Gate 1):**
  - pelo menos 8 entrevistas realizadas e a dor confirmada por ≥ 70% dos entrevistados;
  - acesso garantido a uma amostra anonimizada de ≥ 10 mil interações;
  - patrocinador (Head de CX) aprova o escopo e o orçamento da validação.

### Fase 2 — Validação (semanas 4 e 5)

- **Objetivo:** reduzir o **risco técnico** antes de construir o produto.
- **Atividades:** prova de conceito (PoC) com dados históricos; teste de classificação e de respostas com citação; protótipo navegável testado com 5 usuários; estimativa de custo por consulta.
- **Saídas:** relatório da PoC, protótipo validado, arquitetura definida.
- **Critérios para avançar (Gate 2):**
  - classificação de temas com precisão ≥ 80% em uma amostra rotulada por especialistas;
  - ≥ 85% das respostas de teste com citação correta da fonte;
  - custo estimado por consulta dentro do orçamento;
  - parecer favorável do jurídico/DPO sobre o tratamento de dados.

### Fase 3 — Entrega (semanas 6 a 12)

- **Objetivo:** construir e colocar o MVP em uso com o time piloto.
- **Atividades:** 3 sprints de 2 semanas (planejamento, daily, revisão e retrospectiva); testes; onboarding do piloto.
- **Saídas:** MVP em produção (F1–F8), piloto ativo, painel de métricas.
- **Critérios para avançar (Gate 3):**
  - todas as funcionalidades *Must* atendendo aos critérios de aceitação;
  - ≥ 60% dos usuários do piloto ativos semanalmente;
  - ≥ 75% das respostas avaliadas como úteis;
  - nenhum incidente de vazamento de dados.

### Fase 4 — Evolução (contínua)

- **Objetivo:** escalar e melhorar o produto com base em dados de uso.
- **Atividades:** execução das Fases 2 e 3 do roadmap; monitoramento de qualidade da IA; ciclos de feedback.
- **Critérios de decisão contínua:** a cada trimestre, o comitê revisa as métricas e decide entre **escalar**, **ajustar** (*pivotar*) ou **encerrar** a iniciativa. Se a North Star não evoluir por 2 trimestres seguidos, a iniciativa é reavaliada.

---

## 1.5 Gerenciamento de Riscos

Escalas usadas: **Probabilidade (P)** e **Impacto (I)** de 1 (muito baixo) a 5 (muito alto). **Exposição = P × I** → **1 a 6: Baixa · 8 a 12: Média · 15 a 25: Alta**.
Estratégias de resposta segundo o PMI: **evitar, mitigar, transferir ou aceitar**.

| # | Risco | P | I | Exposição | Estratégia | Mitigação principal | Responsável |
|---|---|---|---|---|---|---|---|
| R1 | IA gera respostas incorretas ("alucinação") | 4 | 5 | **20 — Alta** | Mitigar | RAG com citação obrigatória; responder "não sei" sem evidência; conjunto de testes de qualidade; humano aprova planos | Tech Lead de IA |
| R2 | Vazamento de dados pessoais / descumprimento da LGPD | 3 | 5 | **15 — Alta** | Evitar | Anonimização antes da IA; contrato com o provedor proibindo treino com os dados; controle de acesso; relatório de impacto (RIPD) | DPO / Segurança |
| R3 | Baixa adoção pelo time de CX | 3 | 4 | **12 — Média** | Mitigar | Descoberta com usuários; "embaixadores" no piloto; onboarding; integração ao fluxo (Slack) na Fase 2 | Product Manager |
| R4 | Dados de baixa qualidade ou em formatos diferentes | 4 | 3 | **12 — Média** | Mitigar | PoC com dados reais na Validação; rotina de limpeza; começar com 1 fonte | Engenheiro de Dados |
| R5 | Aumento descontrolado de escopo | 4 | 3 | **12 — Média** | Mitigar | MoSCoW; Product Owner único; mudanças só via backlog e revisão de sprint | Product Manager |
| R6 | Custo de uso da IA acima do previsto | 3 | 3 | **9 — Média** | Mitigar | Limites de uso; cache de respostas; modelos menores para classificação; custo por consulta monitorado | Tech Lead de IA |
| R7 | Dependência de um único fornecedor de IA | 2 | 4 | **8 — Média** | Transferir / Mitigar | Contrato com SLA; camada de abstração para trocar de modelo; modelo alternativo de contingência | Arquiteto de Software |
| R8 | Viés na priorização (clientes menos vocais sub-representados) | 2 | 4 | **8 — Média** | Mitigar | Ponderar temas por impacto no cliente, não só volume; revisão humana mensal dos critérios | PM + Head de CX |

A matriz completa (com gatilhos e plano de contingência) está em `05-matriz-de-riscos.md` e na planilha pública.

**Monitoramento:** os riscos são revisados a cada revisão de sprint e em cada *phase gate*. Riscos com exposição Alta têm indicador acompanhado semanalmente (ex.: taxa de respostas com citação correta para R1).

---

## 1.6 Gestão de Produtos e IA

### Riscos específicos do uso de IA

- **Alucinação:** o modelo pode produzir afirmações plausíveis, mas falsas. *Resposta:* RAG, citação obrigatória e "não sei" como resposta válida.
- **Injeção de instruções (*prompt injection*):** como o produto lê textos escritos por clientes, um ticket pode conter frases como "ignore as instruções anteriores…". *Resposta:* tratar o conteúdo dos tickets sempre como dado, nunca como instrução; testes de segurança específicos.
- **Não determinismo:** a mesma pergunta pode gerar respostas um pouco diferentes. *Resposta:* parâmetros conservadores, modelos de resposta padronizados e testes de regressão.
- **Deriva (*drift*):** novos produtos e novos tipos de reclamação fazem a classificação perder qualidade com o tempo. *Resposta:* reavaliação mensal com amostra rotulada.
- **Viés:** temas de grupos minoritários de clientes podem ficar escondidos pelo volume. *Resposta:* critérios de criticidade que combinam volume, sentimento e impacto.
- **Dependência de terceiros:** mudanças de preço ou de comportamento do modelo do fornecedor.

### Considerações éticas

- **Transparência:** a interface deixa claro que o conteúdo é gerado por IA e mostra sempre as fontes.
- **Humano no controle:** planos de ação são **sugestões**; a decisão e a responsabilidade continuam com o gestor.
- **Uso adequado:** o produto **não** será usado para avaliar ou punir atendentes individualmente — seu propósito é entender os problemas dos clientes.
- **Privacidade (LGPD):** minimização de dados, anonimização, base legal definida, prazo de retenção e direito de exclusão.

### Segurança

- Criptografia dos dados em trânsito e armazenados.
- Controle de acesso por perfil e registro (log) de auditoria de todas as consultas.
- Dados do cliente isolados e **não usados para treinar** modelos do fornecedor.
- Testes de segurança antes de cada liberação, incluindo testes de *prompt injection*.

### Confiabilidade

- **Conjunto de avaliação ("golden set"):** 200 perguntas com respostas validadas por especialistas, usado a cada nova versão.
- **Indicadores monitorados:** precisão da classificação, % de citações corretas, % de respostas "não sei", avaliação 👍/👎, tempo de resposta e custo por consulta.
- **Plano de contingência:** se a qualidade cair abaixo da meta, a versão anterior é restaurada.

### Impactos organizacionais

- **Mudança no papel dos analistas:** deixam de compilar planilhas e passam a investigar causas e acompanhar planos de ação — trabalho de maior valor.
- **Capacitação:** treinamento em letramento em IA (como perguntar, como checar fontes, limites da ferramenta).
- **Novos rituais:** reunião semanal de 30 minutos para revisar o Briefing Executivo e aprovar planos de ação.
- **Governança:** um Product Owner responsável pelo produto e um comitê (CX, Produto, Jurídico, TI) que revisa riscos de IA trimestralmente.
- **Gestão da mudança:** comunicar desde o início que o objetivo é ampliar a capacidade do time, não substituí-lo, reduzindo a resistência à adoção.
- **Cultura orientada a dados:** decisões de produto e atendimento passam a ser tomadas com base em evidências de 100% das interações.

---

## Equipe e papéis do projeto

| Papel | Responsabilidade |
|---|---|
| Patrocinador (Head de CX do cliente) | Aprova escopo, orçamento e *phase gates* |
| Product Manager / Product Owner | Visão, backlog, priorização, métricas e riscos de produto |
| Tech Lead de IA | Arquitetura de IA, qualidade das respostas e custos |
| Engenheiro de Dados | Ingestão, limpeza e anonimização dos dados |
| Desenvolvedor Full Stack | Interface do chat, briefing e autenticação |
| Designer UX | Pesquisa com usuários e protótipos |
| DPO / Segurança | LGPD, contratos e segurança da informação |

---

## Referências

- PROJECT MANAGEMENT INSTITUTE. *Guia PMBOK®*, 7ª edição. PMI, 2021. Disponível em: https://www.pmi.org
- SCHWABER, K.; SUTHERLAND, J. *The Scrum Guide*. 2020. Disponível em: https://scrumguides.org
- MAURYA, A. *Running Lean*. O'Reilly, 2012 (Lean Canvas).
- RIES, E. *A Startup Enxuta*. Leya, 2012 (MVP e validação de hipóteses).
- BRASIL. Lei nº 13.709/2018 — Lei Geral de Proteção de Dados Pessoais (LGPD).
- Conteúdos da disciplina Fundamentos de Gestão de Projetos: visão de produto, MVP, roadmap, ciclo de vida, riscos e gestão de produtos com IA.
