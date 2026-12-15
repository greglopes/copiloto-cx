# Copiloto CX — Matriz de Riscos

**Escalas:** Probabilidade (P) e Impacto (I) de 1 (muito baixo) a 5 (muito alto).
**Exposição = P × I** → 🟢 1–6 Baixa · 🟡 8–12 Média · 🔴 15–25 Alta.
**Estratégias (PMI):** evitar, mitigar, transferir, aceitar.

| # | Risco | Categoria | P | I | Exposição | Estratégia | Plano de mitigação | Gatilho (sinal de alerta) | Plano de contingência | Responsável |
|---|---|---|---|---|---|---|---|---|---|---|
| R1 | IA gera respostas incorretas (alucinação) | Técnico / IA | 4 | 5 | 🔴 20 | Mitigar | RAG com citação obrigatória; resposta "não sei" sem evidência; golden set de 200 perguntas; plano de ação só vale após aprovação humana | Citações corretas < 85% ou 👍 < 70% | Restaurar versão anterior; restringir o chat a perguntas de contagem até corrigir | Tech Lead de IA |
| R2 | Vazamento de dados pessoais / LGPD | Legal / Segurança | 3 | 5 | 🔴 15 | Evitar | Anonimização antes da IA; contrato com o provedor proibindo treino com os dados; criptografia; controle de acesso; RIPD | Dado pessoal encontrado em resposta ou log | Suspender o processamento, acionar o DPO e o plano de resposta a incidentes | DPO / Segurança |
| R3 | Baixa adoção pelo time de CX | Mercado / Pessoas | 3 | 4 | 🟡 12 | Mitigar | Descoberta com usuários; embaixadores no piloto; onboarding; ritual semanal do briefing | Usuários ativos semanais < 40% | Entrevistas de saída; ajustar o produto ao fluxo atual (e-mail/Slack) | Product Manager |
| R4 | Dados de baixa qualidade ou em formatos diferentes | Técnico / Dados | 4 | 3 | 🟡 12 | Mitigar | PoC com dados reais; rotina de limpeza e validação no upload; começar com 1 fonte | > 10% de registros rejeitados na importação | Reduzir escopo a um canal; limpeza assistida com o cliente | Engenheiro de Dados |
| R5 | Aumento descontrolado de escopo | Gestão | 4 | 3 | 🟡 12 | Mitigar | MoSCoW; Product Owner único; mudanças só via backlog | Meta da sprint não cumprida 2 vezes seguidas | Renegociar escopo com o patrocinador; mover itens para a Fase 2 | Product Manager |
| R6 | Custo de IA acima do previsto | Financeiro | 3 | 3 | 🟡 9 | Mitigar | Limite de consultas por usuário; cache; modelos menores para classificação | Custo mensal > 120% do orçamento | Reduzir frequência de reprocessamento; trocar modelo | Tech Lead de IA |
| R7 | Dependência de um único fornecedor de IA | Fornecedor | 2 | 4 | 🟡 8 | Transferir / Mitigar | Contrato com SLA; camada de abstração; modelo alternativo homologado | Indisponibilidade > 4h ou reajuste > 30% | Migrar para o modelo alternativo | Arquiteto de Software |
| R8 | Viés na priorização (temas de clientes menos vocais escondidos) | Ético / IA | 2 | 4 | 🟡 8 | Mitigar | Criticidade = volume + sentimento + impacto; revisão humana mensal | Tema crítico identificado fora do top 5 | Ajustar pesos do critério de criticidade | PM + Head de CX |

## Mapa de calor (Probabilidade × Impacto)

| P \ I | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | | | | | |
| **4** | | | R4, R5 | | **R1** |
| **3** | | | R6 | R3 | **R2** |
| **2** | | | | R7, R8 | |
| **1** | | | | | |

## Rotina de gestão dos riscos

- **Revisão:** a cada revisão de sprint (quinzenal) e em todo *phase gate*.
- **Riscos 🔴:** indicador de gatilho acompanhado semanalmente.
- **Novos riscos:** qualquer membro pode registrar; o PM avalia em até 2 dias úteis.
