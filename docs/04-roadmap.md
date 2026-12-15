# Copiloto CX — Roadmap do Produto

Formato **Agora / Próximo / Depois (Now / Next / Later)**: quanto mais distante a fase, menor o nível de detalhe e de compromisso com datas — porque a incerteza é maior. Cada fase só começa quando a anterior atinge sua métrica de saída.

```
  AGORA (meses 1–3)          PRÓXIMO (meses 4–6)          DEPOIS (meses 7–12)
┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
│ "Pergunte aos seus   │──▶│ "Do insight à ação"  │──▶│ "Copiloto proativo"  │
│  dados"              │   │                      │   │                      │
│ Validar valor com    │   │ Integrar ao dia a    │   │ Antecipar problemas  │
│ 1 time piloto        │   │ dia e acompanhar     │   │ e escalar            │
└──────────────────────┘   └──────────────────────┘   └──────────────────────┘
```

## Fase 1 — AGORA: "Pergunte aos seus dados" (meses 1 a 3)

**Objetivo:** provar que o Copiloto gera respostas úteis e confiáveis e acelera a análise.

| Etapa | Período | Entregáveis |
|---|---|---|
| Descoberta | Semanas 1–3 | 8+ entrevistas, personas, Lean Canvas, hipótese do MVP, backlog priorizado |
| Validação (PoC) | Semanas 4–5 | Prova de conceito com dados históricos, protótipo testado com 5 usuários, arquitetura |
| Entrega do MVP | Semanas 6–11 | Sprint 1 (dados seguros), Sprint 2 (chat com citações), Sprint 3 (briefing e planos de ação) |
| Piloto | Semana 12 → | 10 usuários usando o MVP, painel de métricas |

**Métrica de saída:** ≥ 75% respostas úteis · ≥ 3 planos de ação aprovados por semana · tempo até o insight < 10 min.

## Fase 2 — PRÓXIMO: "Do insight à ação" (meses 4 a 6)

**Objetivo:** colocar o Copiloto no fluxo de trabalho do time e garantir que os insights virem ações executadas.

**Entregáveis:**
- Integração via API com o helpdesk (Zendesk/Freshdesk) — fim do upload manual de CSV;
- Bot no Slack/Teams para perguntar sem sair do chat da empresa;
- Alertas automáticos de pico de temas;
- Planos de ação com responsável, prazo e status (acompanhamento);
- Painel de tendências por tema ao longo do tempo;
- Expansão para 3 times.

**Métrica de saída:** ≥ 60% dos planos de ação concluídos no prazo · ≥ 70% de usuários ativos semanais.

## Fase 3 — DEPOIS: "Copiloto proativo" (meses 7 a 12)

**Objetivo:** antecipar problemas e gerar impacto mensurável no negócio.

**Entregáveis:**
- Recomendações proativas ("o tema X está crescendo; sugerimos…") sem precisar perguntar;
- Previsão de risco de cancelamento (churn) a partir das interações;
- Suporte a múltiplos idiomas e múltiplos times/unidades;
- Integração com Jira para enviar problemas direto ao time de produto;
- Painel de ROI (horas economizadas, reclamações evitadas).

**Métrica de saída:** redução de reclamações recorrentes e de cancelamentos ligados aos temas tratados.

## Como montar no FigJam

- 3 colunas: **AGORA** (verde), **PRÓXIMO** (amarelo), **DEPOIS** (azul).
- No topo de cada coluna: tema, período e objetivo.
- Um *sticky note* por entregável.
- No rodapé de cada coluna: a métrica de saída (*gate* para a próxima fase).
- Uma faixa abaixo com o ciclo de vida: Descoberta → Validação → Entrega → Evolução.
