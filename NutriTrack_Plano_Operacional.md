# NutriTrack — Plano Operacional Executável
**Primeiros 90 dias | Data: 27/03/2026**

---

## 1 — ROADMAP DOS PRIMEIROS 90 DIAS

### FASE 1 — PRÉ-LANÇAMENTO (Semanas 1–4)

**Objetivo principal:** Garantir produto estável no Android + lista de espera com >1.000 inscritos antes de lançar.

**O que construir:**
- Scanner funcional com precisão testada em 500+ alimentos brasileiros
- Onboarding em ≤3 telas (nome → objetivo → primeiro scan)
- Trial flow completo (signup → trial 7 dias → scanner liberado → paywall)
- Landing page com contador de lista de espera visível
- Links rastreados separados: TikTok, Instagram, parceiros

**O que testar:**
- Trial flow em 20+ dispositivos Android reais (Moto G, Samsung A, Xiaomi Redmi)
- Tempo do onboarding até primeiro scan (<60 segundos)
- Scanner em condições reais: luz ruim, prato misturado, alimento parcialmente visível
- Conversão da landing page (visitante → inscrição na lista)

**O que medir:**
- Inscrições na lista de espera (meta: 1.000)
- Seguidores TikTok (meta: 5.000)
- Taxa de conclusão do onboarding em testes internos (meta: >85%)
- Bugs de trial encontrados e corrigidos

**O que evitar:**
- Lançar antes de testar trial no Android
- Gastar tempo com YouTube
- Criar features além do scanner + tracking básico
- Postar no Instagram sem identidade visual definida

---

### FASE 2 — LANÇAMENTO (Semanas 5–8)

**Objetivo principal:** 3.000 downloads na primeira semana + reviews positivos na Store.

**O que construir:**
- Push notification in-app para pedir review (gatilho: após 3º scan bem-sucedido)
- Kit de parceiros: template de vídeo + roteiro + link rastreado individual
- Dashboard interno de métricas: downloads/dia, trial starts, conversão trial→pago, retenção D1/D7

**O que testar:**
- 2 formatos de TikTok (Formato A: alimento → scan → revelação / Formato B: pessoa real + reação de surpresa)
- 5 variações de cada formato/dia × 14 dias = 140 vídeos
- Impulsionamento com R$50 nos vídeos que passarem 20K views orgânicas
- Momento ideal para pedir review (após 1º scan vs. após 3º scan vs. após 3 dias)

**O que medir:**
- Downloads/dia (meta semana 1: 400+/dia = 3.000 na semana)
- Trial starts / download (meta: >60%)
- Reviews na Store (meta: 100+ reviews, nota >4.7)
- Views por vídeo no TikTok (identificar padrão viral >50K)
- CAC orgânico vs. pago

**O que evitar:**
- Expandir para canais novos antes de validar TikTok
- Ignorar reviews negativos na Store
- Perder o momentum da lista de espera por atraso técnico
- Focar em vaidade (seguidores) em vez de conversão (downloads)

---

### FASE 3 — PRIMEIRA TRAÇÃO (Semanas 9–12)

**Objetivo principal:** Validar retenção D7 >30% + encontrar CAC sustentável.

**O que construir:**
- Feature de streak/progresso semanal (gamificação leve p/ retenção)
- Push notifications personalizadas D3, D7, D14 (re-engajamento)
- Relatório semanal automático para o usuário ("Seu resumo da semana")
- Dashboard de parceiros: quem está convertendo, quem não está

**O que testar:**
- Preço: R$9,90/semana vs. R$29,90/mês vs. R$149,90/ano
- Onboarding simplificado vs. onboarding com goal-setting
- Push notification D7 com diferentes mensagens
- Tráfego pago escalado (R$500→R$2.000/semana) nos formatos validados

**O que medir:**
- Retenção D7 (meta: >30%) — se <20%, parar aquisição e corrigir produto
- Retenção D30 (meta: >15%)
- LTV estimado (trial→pago × ARPU × tempo médio)
- ROI do tráfego pago por formato de criativo
- NPS in-app (meta: >50)

**O que evitar:**
- Escalar aquisição sem retenção D7 validada
- Lançar segundo app ou feature periférica
- Expandir para outro país
- Abandonar TikTok depois do primeiro viral

---

## 2 — TOP 10 DECISÕES CRÍTICAS (ORDEM DE IMPACTO)

| # | Decisão | Deadline | Impacto |
|---|---------|----------|---------|
| 1 | **Android-first ou dual-launch?** Se Android, cobre 80% do BR. Se dual, dobra o QA. | Semana 1 | Define mercado endereçável |
| 2 | **Trial de 3 ou 7 dias?** 7 dias dá mais tempo pro hábito se formar. FitCal usa 3. | Semana 1 | Define conversão trial→pago |
| 3 | **Precisão declarada: qual número?** Testar em 500 alimentos e declarar o real. | Semana 2 | Define credibilidade permanente |
| 4 | **Preço de assinatura** | Semana 3 | Define unit economics |
| 5 | **Scanner como hero feature única no lançamento** — nada mais | Semana 1 | Define foco do time |
| 6 | **Comunidade em WhatsApp ou Telegram** (não Discord) | Semana 1 | Define canal de retenção |
| 7 | **Momento de pedir review na Store** (após qual ação do usuário) | Semana 4 | Define velocidade de review acúmulo |
| 8 | **Budget de tráfego pago para impulsionar virais** (quanto reservar) | Semana 4 | Define capacidade de escalar orgânico |
| 9 | **Critérios go/no-go para lançamento** (lista de espera >500? Trial testado em >20 devices?) | Semana 3 | Evita lançamento prematuro |
| 10 | **Seleção dos 15 parceiros mid-tier** (com quem, qual comissão, qual kit) | Semana 3 | Define aquisição via UGC |

---

## 3 — PLANO DE CONTEÚDO INICIAL

### Volume

| Canal | Semanas 1–4 | Semanas 5–8 | Semanas 9–12 |
|-------|-------------|-------------|--------------|
| TikTok | 3–5/dia | 5–8/dia | 3–5/dia (formato validado) |
| Instagram Reels | 1–2/dia | 2–3/dia | 2–3/dia |
| YouTube | 0 | 0 | 1/semana (se houver história) |
| WhatsApp/Telegram | 3 msgs/semana | 5 msgs/semana | 3 msgs/semana |

### Formatos (apenas 3 no início)

**Formato 1 — "Revelação calórica"** (15–30s)
Alimento brasileiro cotidiano → scanner → número revelado → reação de surpresa.
Exemplos: PF, açaí, coxinha, pão de queijo, marmita fitness.

**Formato 2 — "Primeira vez"** (15–45s)
Pessoa real usando o NutriTrack pela primeira vez. Gravação espontânea da reação.

**Formato 3 — "Duelo de pratos"** (30–60s)
Dois alimentos comparados: "Burger King vs. PF da esquina: qual tem mais caloria?" Gera debate nos comentários.

### Narrativa central
**"Saiba o que come. Sem complicar."**

### Meta mínima
- Semana 4: 1 vídeo com >50K views
- Semana 8: 1 vídeo com >200K views
- Semana 12: formato viral identificado e replicável

---

## 4 — PLANO DE PRODUTO INICIAL

### Features obrigatórias antes de lançar

1. Scanner de alimentos por foto com resultado em <3 segundos
2. Tela de resultado: calorias + macros + contexto ("X% da sua meta diária")
3. Tracking diário (somar refeições do dia)
4. Onboarding: nome → objetivo (perder/manter/ganhar) → primeiro scan
5. Trial flow funcional Android + iOS
6. Push notification de retenção D1, D3, D7
7. Pedido de review in-app (após 3º scan)

### Features que podem esperar (pós-lançamento)

- Histórico semanal/mensal
- Streak e gamificação
- Relatório semanal automático
- Metas personalizadas por macro (proteína, carb, gordura)
- Integração com Apple Health / Google Fit
- Barcode scanner (complementar ao visual)

### Features que NÃO devemos construir ainda

- Planos alimentares prontos (escopo muito grande, risco regulatório)
- Chat com nutricionista / IA conversacional (distrai do core)
- Rede social / feed de usuários (complexidade de moderação)
- Versão web / PWA (foco em mobile nativo)
- Integração com wearables
- Marketplace de receitas

---

## 5 — PLANO DE AQUISIÇÃO INICIAL

### Canais prioritários (em ordem)

| Prioridade | Canal | Objetivo | Métrica de sucesso |
|-----------|-------|----------|-------------------|
| 1 | TikTok orgânico | Descoberta + download | Views >50K no formato validado |
| 2 | TikTok pago (impulsionamento) | Escalar o que funciona orgânico | CPI <R$2,00 |
| 3 | Parceiros mid-tier (15–20 criadores) | UGC crível + alcance novo | Downloads rastreados por parceiro |
| 4 | App Store / Google Play (ASO) | Conversão passiva | Ranking top 10 "contador de calorias" |
| 5 | Instagram Reels | Prova social + catálogo | Secundário, não investir pesado |

### Ordem de testes

1. **Semanas 1–4:** TikTok orgânico puro. Testar 2 formatos, 140 vídeos. Identificar qual viraliza.
2. **Semanas 5–6:** Impulsionar com R$50–100 os vídeos >20K views. Medir CPI.
3. **Semanas 5–8:** Ativar parceiros. Medir downloads por parceiro.
4. **Semanas 7–8:** ASO: otimizar título, descrição, screenshots na Store.
5. **Semanas 9–12:** Escalar tráfego pago no formato que converteu melhor. Budget: R$500→R$2.000/semana.

### O que validar primeiro
- Existe um formato de TikTok que gera >50K views com demonstração do scanner?
- Qual é o CPI via impulsionamento de viral orgânico?
- Qual parceiro mid-tier gera mais downloads por post?

---

## 6 — MÉTRICAS QUE REALMENTE IMPORTAM

| # | Métrica | Por que importa | Meta inicial |
|---|---------|----------------|--------------|
| 1 | **Retenção D7** | Prova que o produto resolve algo. Se <20%, parar tudo e corrigir. | >30% |
| 2 | **Trial → Pago (%)** | Valida o modelo de negócio. Sem conversão, sem receita. | >8% |
| 3 | **CPI (Custo por Install)** | Define se a aquisição é sustentável. | <R$2,00 |
| 4 | **Reviews na Store (nota + volume)** | Conversão orgânica da Store depende disso. | >4.7 com 200+ reviews |
| 5 | **Downloads/dia** | Velocidade de crescimento real. | 500/dia até semana 12 |

Métricas que **NÃO** importam agora: seguidores no Instagram, views totais do YouTube, DAU absolute, MRR (antes de validar retenção).

---

## 7 — LISTA DE EXECUÇÃO SEMANAL

### SEMANA 1 — Fundação

- [ ] Decidir: Android-first ou dual-launch
- [ ] Decidir: trial 3 dias ou 7 dias
- [ ] Decidir: comunidade WhatsApp ou Telegram
- [ ] Definir scanner como hero feature (cortar todo o resto do escopo v1)
- [ ] Criar perfil TikTok (@nutritrackpro)
- [ ] Criar landing page com lista de espera + contador visível
- [ ] Criar links rastreados por canal (TikTok, Instagram, parceiros)
- [ ] Publicar 3 vídeos/dia no TikTok (conceito, teaser, "e se você soubesse...")
- [ ] Criar grupo WhatsApp/Telegram para early adopters

### SEMANA 2 — Produto + Conteúdo

- [ ] Testar scanner em 200 alimentos brasileiros. Documentar precisão real.
- [ ] Decidir e publicar número de precisão (ex: 87%)
- [ ] Finalizar onboarding (≤3 telas, <60s até primeiro scan)
- [ ] Publicar 5 vídeos/dia no TikTok (2 formatos diferentes)
- [ ] Abordar primeiros 10 criadores mid-tier (DM + proposta)
- [ ] Lista de espera: meta 300 inscritos

### SEMANA 3 — QA + Parceiros

- [ ] Testar trial flow em 20 dispositivos Android reais
- [ ] Corrigir todos os bugs encontrados
- [ ] Definir preço (semanal/mensal/anual)
- [ ] Definir critérios go/no-go para lançamento
- [ ] Produzir kit de parceiros (template + roteiro + link rastreado)
- [ ] Confirmar 15 parceiros mid-tier com data de ativação
- [ ] Publicar 5 vídeos/dia no TikTok
- [ ] Lista de espera: meta 700 inscritos

### SEMANA 4 — Pré-lançamento final

- [ ] QA final: trial, onboarding, scanner, pagamento — tudo testado
- [ ] Implementar pedido de review in-app (gatilho: após 3º scan)
- [ ] Preparar push notification simultâneo para lista de espera no dia do lançamento
- [ ] Alinhar parceiros: todos publicam na mesma semana do lançamento
- [ ] Publicar 5 vídeos/dia no TikTok
- [ ] Go/no-go check: lista >1.000? Trial testado em >20 devices? Scanner <3s?
- [ ] Se go → submeter app à Store
- [ ] Lista de espera: meta 1.000+ inscritos

---

*Plano operacional derivado da análise competitiva do FitCal.*
*Este é um documento de execução, não de leitura. Cada checkbox é uma tarefa real.*
*Gerado em 27/03/2026.*
