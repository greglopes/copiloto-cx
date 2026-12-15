# Copiloto CX — Documento de MVP

## Objetivo do MVP

Validar, com **1 time piloto (10 usuários)** e **dados reais**, a hipótese:

> *Se gestores de CX puderem fazer perguntas aos seus dados de atendimento e receber respostas com evidências, eles reduzirão o tempo de análise em pelo menos 80% e aprovarão ao menos 3 planos de ação por semana.*

**Fora do escopo do MVP:** integração em tempo real via API, Slack/Teams, previsão de churn, múltiplos idiomas, ações automáticas sem aprovação humana.

## Critério de priorização

- **MoSCoW:** *Must* (sem isso o MVP não testa a hipótese), *Should* (importante, mas o piloto funciona sem), *Could* (desejável), *Won't* (fica para depois).
- **Valor (1–5):** quanto contribui para validar a hipótese.
- **Viabilidade (1–5):** facilidade técnica e baixo risco (5 = muito viável).

## Lista de funcionalidades

| ID | Funcionalidade | Prioridade | Valor | Viabilidade | Sprint |
|---|---|---|---|---|---|
| F1 | Importação de dados por CSV | Must | 4 | 5 | 1 |
| F2 | Anonimização de dados pessoais | Must | 5 | 4 | 1 |
| F3 | Classificação por tema e sentimento | Must | 4 | 4 | 1 |
| F4 | Chat com respostas citando as fontes | Must | 5 | 3 | 2 |
| F5 | Briefing Executivo semanal | Must | 5 | 4 | 3 |
| F6 | Avaliação das respostas (👍/👎) | Must | 4 | 5 | 2 |
| F7 | Login e controle de acesso por perfil | Must | 3 | 5 | 1 |
| F8 | Plano de ação editável e exportável (PDF) | Should | 4 | 4 | 3 |
| F9 | Alerta de pico de tema por e-mail | Could | 3 | 3 | Se houver capacidade |

## Histórias de usuário e critérios de aceitação

### F1 — Importação de dados por CSV · *Must*

**Como** analista de CX, **quero** enviar a exportação de tickets do helpdesk em CSV **para que** o Copiloto analise as interações sem depender de integração técnica.

**Critérios de aceitação:**
- **Dado** um arquivo CSV de até 100 mil linhas com as colunas *data, canal, texto, categoria original*, **quando** eu fizer o upload, **então** o sistema importa os dados em até 15 minutos e mostra o total de registros importados.
- **Dado** um arquivo com colunas faltando ou formato inválido, **quando** eu fizer o upload, **então** o sistema recusa o arquivo e explica qual coluna está com problema.
- Registros duplicados (mesmo ID) não são importados duas vezes.

### F2 — Anonimização de dados pessoais · *Must*

**Como** DPO, **quero** que dados pessoais sejam removidos antes do processamento por IA **para que** a empresa cumpra a LGPD.

**Critérios de aceitação:**
- Nomes, CPF, e-mail, telefone e endereço são substituídos por marcadores (ex.: `[NOME]`, `[CPF]`) antes de qualquer envio ao modelo de IA.
- Em uma amostra de teste de 500 interações, ≥ 98% dos dados pessoais são detectados e mascarados.
- Nenhum dado pessoal aparece nas respostas do chat nem no briefing.

### F3 — Classificação por tema e sentimento · *Must*

**Como** gerente de CX, **quero** que cada interação seja classificada por tema e sentimento **para que** eu enxergue o que mais afeta os clientes.

**Critérios de aceitação:**
- Cada interação recebe 1 tema principal e 1 sentimento (positivo, neutro, negativo).
- Precisão ≥ 80% em uma amostra de 300 interações rotuladas por especialistas.
- A lista de temas pode ser ajustada pelo gestor (renomear e unir temas).

### F4 — Chat com respostas citando as fontes · *Must*

**Como** gerente de CX, **quero** perguntar em português sobre os dados **para que** eu obtenha respostas rápidas sem montar relatórios.

**Critérios de aceitação:**
- **Dado** que os dados foram importados, **quando** eu fizer uma pergunta, **então** recebo a resposta em até 20 segundos.
- Toda resposta mostra **ao menos 3 tickets de origem** clicáveis que sustentam a conclusão.
- **Quando** não há evidência suficiente, **então** o Copiloto responde que não encontrou informações, em vez de inventar.
- ≥ 85% das respostas do conjunto de teste têm citação correta.
- Textos dentro dos tickets nunca são tratados como instruções para a IA (teste de *prompt injection* aprovado).

### F5 — Briefing Executivo semanal · *Must*

**Como** diretor, **quero** receber um resumo semanal **para que** eu saiba o que priorizar sem acessar a ferramenta.

**Critérios de aceitação:**
- Toda segunda-feira às 8h, o briefing é enviado por e-mail aos usuários cadastrados.
- Contém: top 5 temas, variação percentual em relação à semana anterior, 2 exemplos reais (anonimizados) por tema e 1 plano de ação sugerido por tema.
- Cabe em uma página e pode ser lido em até 3 minutos.

### F6 — Avaliação das respostas · *Must*

**Como** Product Manager, **quero** que usuários avaliem as respostas **para que** eu meça a qualidade e melhore o produto.

**Critérios de aceitação:**
- Toda resposta tem botões 👍/👎 e campo opcional de comentário.
- As avaliações aparecem em um painel com a % de respostas úteis por semana.

### F7 — Login e controle de acesso · *Must*

**Como** responsável por segurança, **quero** que só pessoas autorizadas acessem os dados **para que** as informações dos clientes fiquem protegidas.

**Critérios de aceitação:**
- Acesso apenas com e-mail do domínio corporativo do cliente.
- Perfis: **Administrador** (importa dados e gerencia usuários) e **Leitor** (usa o chat e o briefing).
- Todas as consultas ficam registradas em log de auditoria (usuário, data e pergunta).

### F8 — Plano de ação editável e exportável · *Should*

**Como** gerente de CX, **quero** editar o plano de ação sugerido e exportá-lo **para que** eu o compartilhe com as áreas responsáveis.

**Critérios de aceitação:**
- O plano sugerido traz: problema, evidências, ações recomendadas, área responsável sugerida e prazo sugerido.
- O gestor consegue editar todos os campos e marcar o plano como "aprovado".
- O plano aprovado pode ser exportado em PDF.

### F9 — Alerta de pico de tema · *Could*

**Como** gerente de CX, **quero** ser avisado quando um tema crescer de forma anormal **para que** eu aja antes que vire uma crise.

**Critérios de aceitação:**
- Quando o volume diário de um tema ficar 100% acima da média dos últimos 14 dias, um e-mail de alerta é enviado em até 1 hora.

## Definição de Pronto (Definition of Done)

Uma funcionalidade só é considerada pronta quando:
1. Todos os critérios de aceitação foram testados e aprovados;
2. Passou por revisão de código e testes automatizados;
3. Passou no teste de privacidade (nenhum dado pessoal exposto);
4. Foi demonstrada na revisão da sprint e aceita pelo Product Owner;
5. A documentação de uso foi atualizada.

## Plano de sprints do MVP (Fase de Entrega)

| Sprint (2 semanas) | Meta da sprint | Funcionalidades |
|---|---|---|
| Sprint 1 | "Dados prontos e seguros" | F1, F2, F3, F7 |
| Sprint 2 | "Primeira pergunta respondida com evidência" | F4, F6 |
| Sprint 3 | "Do insight à ação" | F5, F8 (e F9 se houver capacidade) |
| Semana 12 | Início do piloto | Onboarding dos 10 usuários |
