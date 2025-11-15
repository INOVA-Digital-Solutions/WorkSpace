# 1. Síntese Executiva (máx. 6 frases)

* **Primeiro serviço a vender:** Chatbot de suporte e FAQ inteligente para pequenas empresas (prestadores de serviço, e-commerce regional, consultórios), entregue como setup “pronto para operar” no site/WhatsApp com triagem básica e fallback humano.
* **MVP inicial com qualidade mínima estável:** FAQ + fluxos de triagem (3 caminhos principais), respostas baseadas em base de conhecimento PDF/FAQ, fallback para contato humano e logs. Tempo de resposta <3s e taxa de acerto de intenções ≈70–80% nas perguntas frequentes.
* **Rota mais rápida para R$ 2.000 em 30 dias:** Vender 10–20 implementações a R$100–R$200 (ticket médio recomendado R$ 100–150), ofereça setup rápido + 14 dias de ajustes e 1 upsell (memória e integração API).
* **Ticket médio recomendado:** R$ 100 (faixa R$ 50–200 — R$100 equilibra valor percebido e conversão).
* **3 passos críticos para as próximas 72 horas:** 1) montar e testar MVP técnico local (bot web + webhook simples); 2) criar uma landing page simples + 3 cases/fake-data; 3) iniciar outreach (lista de 30 prospects e pitch curto por WhatsApp/DM/email).

---

# 2. Pré-requisitos & Ferramentas gratuitas / low-cost

## O que precisa dominar (mínimo)

* **Conceitos:** intents, entities, diálogo baseado em contexto, fallback, logging, métricas (CSAT proxies: taxa de resolução na 1ª resposta).
* **Técnicos:** Python básico para integrar APIs; HTTP/webhooks; JSON; uso de CLI e Git; noções de Docker (opcional).
* **IA & vetores:** embeddings, indexação vetor, recalls (retrieval-augmented generation, RAG).
* **Automação:** triggers, webhooks, Zapier/Make alternativas (n8n).
* **Privacidade/legais:** consentimento de uso de dados, aviso de uso de IA.

## Ferramentas gratuitas / open-source / free tiers recomendadas

* **Orquestração / frameworks:**

  * **LangChain (Python)** — gratuito, ecossistema para RAG + agents.
  * **LlamaIndex (opcional)** — indexação de documentos para RAG (free).
* **Modelos / inference:**

  * **OpenAI (free tier limitada) / pay-as-you-go** — use com cuidado (orçamento R$25 limitado).
  * **Modelos open-source (rodar local ou via API):** Mistral (weights/hosted), Llama 2 (classificação de uso), GPT-Q quantizados via providers gratuitos/low-cost (Hugging Face Inference free tier / repacks) — usar para reduzir custo por token.
* **Vector DBs (free / open):**

  * **Chroma (local / free)** — excelente para MVP.
  * **Milvus (cloud/self-hosted)** — se precisar escalar (tem opções free).
  * **Weaviate (cloud/free tier)** — opção managed.
* **Automação / no-code:**

  * **n8n (self-hosted gratuito / cloud trial)** — automações e fluxos.
  * **Make (free tier)** — integrações prontas (WhatsApp via Twilio ainda paga).
* **WhatsApp / Instagram integrations:**

  * **WhatsApp Business API via providers (Twilio, Zenvia) — pagam por mensagem; custo real > 0.**
  * **Alternativa low-cost:** WhatsApp Business App com resposta rápida + webhook via **Chat-API** (verifique conformidade) — trade-off legal.
* **Frontend / widgets:**

  * **Botpress (open-source)** — chat widget + backend.
  * **Rasa (open-source)** — mais trabalho, porém robusto para intent classification.
* **Development / hosting barato:**

  * **Railway / Render / Fly.io (free tiers)** — hospedar webhook e API.
  * **Vercel / Netlify (free)** — landing/página de oferta.
* **Armazenamento de arquivos:** Google Drive / Dropbox (free tiers) para KB inicial.
* **Observability / logs:** Sentry free tier, ou logging simples em arquivos + Google Sheets via API.

> **Nota prática:** com R$25 priorize: Chroma (local), LangChain, um modelo open/free (Hugging Face hosted) e um host gratuito (Railway/Render free tier) para o webhook. Use WhatsApp Business App para prospecção inicial, e ofereça integração de API/WhatsApp via provider pago como upsell.

---

# 3. Três Rotas de Monetização (somente atendimento)

> Para cada rota: objetivo, KPI, prazo, currículo modular, MVP vendável, ferramentas, checklist e custo estimado.

---

## Rota 1 — Chatbots de suporte e FAQ inteligente

**Objetivo:** Substituir/responder 60–80% das perguntas frequentes no site/landing page e reduzir carga humana.
**KPI:** Taxa de resolução automática (target 70%), tempo médio para resposta (<3s), taxa de fallback para humano (<30%).
**Prazo:** ≤30 dias.

### Currículo modular semanal (materiais gratuitos)

* **Semana 1:** Basics: LangChain quickstart, Chroma quickstart, exemplos de RAG (docs oficiais).
* **Semana 2:** Treinar intents simples (Rasa docs/basic NLU) + criar KB (PDF→text).
* **Semana 3:** Integração widget (Botpress) + hosting gratuito (Vercel/Railway).
* **Semana 4:** Testes A/B, métricas, pitch comercial + landing.

### MVP vendável

* **Escopo:** widget no site + 200 FAQs/KB (transformado em embeddings), 3 fluxos de triagem (vendas, suporte, reclamação), fallback para e-mail/WhatsApp.
* **Entregáveis:** script de instalação (1 click), painel básico de logs (Google Sheet), README de admin, 7 dias de suporte para ajustes.
* **Prompts (system/user):** incluir no fim (exemplos).
* **Parâmetros recomendados:** ver seção 7.

### Ferramentas

* LangChain + Chroma + modelo HF gratuito (small) ou OpenAI (pay-per-use) + Botpress widget + Vercel site.

### Checklist de qualidade mínima

* KB indexado e pesquisável.
* 50 perguntas testadas com precisão ≥70%.
* Fallback humano funcional.
* Latência <5s.
* Consentimento de uso de IA visível.

### Custo estimado

* **Próximo de zero:** usando Chroma local + HF free tier + hosting free (trade-off: risco de rate limits e menor robustez).
* **Trade-off:** menos estabilidade/performance; uso de OpenAI melhora qualidade, aumenta custo.

---

## Rota 2 — Agentes internos de atendimento e triagem

**Objetivo:** Automatizar triagem e encaminhamento interno (tickets, priorização, sugestão de resposta para humano).
**KPI:** Tempo médio de triagem humano reduzido >40%, taxa de encaminhamento correto >80%.
**Prazo:** 14–30 dias.

### Currículo modular semanal (materiais gratuitos)

* **Semana 1:** RAG e embeddings (LangChain), estrutura de documentos.
* **Semana 2:** Workflows com n8n (self-hosted) e webhooks.
* **Semana 3:** Implementar agentes (LangChain agents) e integração com Google Sheets/Notion/Ticketing (Trello).
* **Semana 4:** Testes internos e playbook para operadores.

### MVP vendável

* **Escopo:** endpoint que recebe mensagem → extrai metadata → classifica intenção → sugere 3 respostas e prioridade → cria ticket em Trello/Sheets.
* **Entregáveis:** API webhook, n8n flow, relatório de métricas, playbook de uso.
* **Prompts system/user:** incluídos mais abaixo.
* **Parâmetros:** ver seção 7.

### Ferramentas

* LangChain + Chroma/LlamaIndex + n8n + Trello/Sheets. Modelo: local quantizado ou HF free.

### Checklist qualidade mínima

* Classificação de intenção com accuracy ≈75% em validação com 100 exemplos.
* Criação de ticket testada em 10 fluxos reais.
* Sugestões de resposta úteis em ≥70% dos casos.

### Custo estimado

* **Baixo:** self-hosting de n8n + Chroma. Possível custo para provider de mensagens se integrar WhatsApp.

---

## Rota 3 — Automação de atendimento WhatsApp/Instagram com IA

**Objetivo:** Responder lead, qualificar, e agendar calls via WhatsApp/DM com IA.
**KPI:** Leads qualificados por dia (target 2–10), taxa de conversão para venda (5–20%).
**Prazo:** 7–30 dias (depende do acesso à API).

### Currículo modular semanal

* **Semana 1:** Entender WhatsApp Business API, alternativas e limitações (docs Twilio/Zenvia).
* **Semana 2:** Criar triagem automatizada + flows (n8n) e integração RAG.
* **Semana 3:** Teste com 10 clientes reais e otimização de prompts.
* **Semana 4:** Escala e automações (scheduling + CRM).

### MVP vendável

* **Escopo:** fluxo de qualificação (5 perguntas), resposta automática, integração com Calendly/Google Calendar, logs no Sheets.
* **Entregáveis:** n8n flow, webhook, documentação, 7 dias de tuning.
* **Prompts:** veja seção 7.

### Ferramentas

* n8n + Twilio (pago) **ou** usar WhatsApp Business App com mensagens automáticas e registrar respostas manualmente (low-cost, porém manual). Instagram via Meta Graph API (configuração exige conta e aprovação).

### Checklist qualidade mínima

* Fluxo de qualificação testado com 20 leads.
* Integração de agendamento funcionando.
* Mensagens conformes à política do canal.

### Custo estimado

* **Próximo de zero (manual):** usar WhatsApp Business App + respostas rápidas — escalável só até certo ponto.
* **Baixo/Moderado (automático):** Twilio/Zenvia (+ mensagens), custo por mensagem — cobrar como serviço recorrente ou taxa de integração. Trade-off: velocidade e automação total vs. custo.

---

# 4. Plano de 4 Semanas (≈35h/semana)

(Usuário pode dedicar 5h/dia = 35h/semana)

## Semana 1 — Fundamentos + MVP técnico

**Objetivo:** Ter MVP rodando localmente (RAG + widget).

* **Dia 1 (5h):** Setup ambiente Python, instalar LangChain, Chroma, criar repo no Git. Entregável: repo com requirements.txt.
* **Dia 2 (5h):** Converter 1–3 documentos/FAQ para texto, pipeline de chunking + embeddings. Entregável: KB indexada (Chroma).
* **Dia 3 (5h):** Integrar modelo HF/OpenAI via LangChain, testar retrieval+generation. Entregável: script `run_bot.py` que responde queries a partir do KB.
* **Dia 4 (5h):** Conectar Botpress/widget simples ou mini chat web (HTML + fetch webhook). Entregável: chat widget funcional local.
* **Dia 5 (5h):** Testes com 50 perguntas reais/simuladas; métricas básicas. Entregável: relatório de precisão.
* **Dia 6 (5h):** Ajustes de prompts, fallback e logs (Google Sheets). Entregável: playbook de fallback.
* **Dia 7 (5h):** Criar landing simples e oferta comercial. Entregável: página Vercel + script de demo.

**Checkpoint / Critério de aprovação:** MVP responde FAQ com ≥70% precisão em 50 queries; widget funcional.

## Semana 2 — Robustez + portfólio + oferta

**Objetivo:** Transformar MVP em produto vendável.

* Templates de proposals, contratos (modelo básico), FAQ do serviço.
* Implementar painel simples (Google Sheets) para logs/CSAT.
* Criar 3 demonstrações com nichos diferentes (p.ex. salão, loja, consultório).
  **Entrega:** 1 página de oferta + 3 demos + contrato padrão.

## Semana 3 — Prospecção ativa + primeiro cliente

**Objetivo:** Vender 1–3 projetos de baixo ticket.

* Public outreach: 30 prospects via WhatsApp/LinkedIn/Instagram — mensagem curta + oferta teste.
* Rodar 1 prova de conceito gratuita (ou paid pilot R$50) para 1 lead estratégico.
  **Entrega:** 3 reuniões marcadas, 1 contrato assinado.

## Semana 4 — Entrega, refinamento, upsell

**Objetivo:** Entregar, coletar feedback, vender upsells (integração, memória).

* Entrega do serviço, 3 dias de tuning, coleta CSAT.
* Oferta de upsell (memória vetor, integração WhatsApp) para clientes existentes.
  **Entrega:** conclusão de projetos e meta de faturamento.

---

# 5. Métricas de Progresso & Rubrica de Prontidão Comercial

| Produto               |                               Métrica para cobrar |                                             Threshold (pronto) |
| --------------------- | ------------------------------------------------: | -------------------------------------------------------------: |
| Chatbot simples       |                      Taxa de resolução automática |                                             ≥70% em 50+ testes |
| Agente de atendimento | Accuracy de classificação + redução tempo triagem |                    ≥75% accuracy, triagem humana reduzida ≥30% |
| Automação com memória |          Relevância de recall (precisão em top-3) | Top-3 contém resposta correta em ≥80% casos (teste 50 queries) |

Outros indicadores: latência média <5s, logs completos, playbook de suporte, contrato assinado, página de oferta ativa.

---

# 6. Erros Críticos (5) e como evitá-los

1. **Não validar com usuário real antes de cobrar.** Evite: faça um quick POC com 1 cliente em troca de desconto/teste.
2. **KB suja ou mal fragmentada (chunks ruins).** Evite: normalize textos, remover ruído, usar chunk=500–800 tokens e over-lap 50 tokens.
3. **Ignorar fallback humano.** Evite: implemente fallback claro, alerta por e-mail/Slack.
4. **Subestimar custo do canal (WhatsApp).** Evite: explicar claramente custos de mensagens e oferecer como upsell.
5. **Prompts frágeis e sem constraints (alucinações).** Evite: sempre usar RAG com verificação de fonte e instrução de system prompt restritivo.

---

# 7. Prompts Avançados (7 exemplos — copy/paste)

> **Formato padrão:** bloco `system` (contexto do agente), `user` (exemplo), parâmetros recomendados.

### Prompt 1 — System: Bot de FAQ (RAG + resposta curta)

```text
SYSTEM:
Você é um assistente de suporte objetivo para a empresa {COMPANY_NAME}. Use apenas informações extraídas da base de conhecimento fornecida (recuperadas pelo sistema). Sempre:
- Responda em português.
- Primeiro parágrafo: resposta curta e direta (máx. 2 frases).
- Segundo parágrafo (se necessário): cite a fonte/arquivo (ex: "Fonte: FAQ - Política de Troca").
- Se a pergunta não estiver na KB, solicite confirmação para abrir ticket e peça contato.
```

USER:
"Como faço para trocar um produto?"

```
Parâmetros recomendados:
- temperature: 0.0
- top_p: 0.9
- max_tokens: 250
- presence_penalty: 0.0
```

**Explicação técnica:** força geração determinística para evitar alucinações; RAG garante base factual.
**Debugging:** se inventar, diminuir `temperature` e validar retrieval (checagem top-k embeddings).

---

### Prompt 2 — System: Agente de triagem e prioridade

```text
SYSTEM:
Você é um triador automático. Recebe mensagem do cliente e deve:
1) classificar intenção (venda, suporte, reclamação, outro),
2) atribuir prioridade (alta/média/baixa) com justificativa curta,
3) sugerir 3 respostas possíveis (curtas) para operador.
Responda em JSON com campos: intent, priority, rationale, suggestions[3].
```

Parâmetros:

* temperature: 0.0
* top_p: 1.0
* max_tokens: 180
* presence_penalty: 0.2

**Técnica de debugging:** comparar com classifier offline (ex.: pequena rede vetorial de intents). Se mismatch >20% em lote, ajustar dataset.

````

### Prompt 3 — System: Agente que usa memória vetorial
```text
SYSTEM:
Você tem acesso a um histórico de conversas (recuperado por embeddings). Ao responder, recupere top-5 memórias, priorize eventos recentes (30 dias) e indique se a resposta reusa informação do histórico. Sempre inclua "Contextos usados: [id1, id2]".
````

Parâmetros:

* temperature: 0.0
* top_p: 0.95
* max_tokens: 220
* presence_penalty: 0.1

**Explicação:** evita repetição e permite personalização.
**Debug:** validar se memórias retornadas são relevantes (human review de 50 casos).

````

### Prompt 4 — System: Resposta segura + fallback
```text
SYSTEM:
Se a pergunta envolver dados sensíveis (pagamento, CPF, saúde), pare e peça verificação humana: "Para sua segurança, este assunto exige atendimento humano. Podemos abrir um chamado?".
````

Parâmetros:

* temperature: 0.0
* max_tokens: 80

**Uso:** reduzir risco legal.

````

### Prompt 5 — User-facing lead qualifier (WhatsApp)
```text
SYSTEM:
Você é um assistente de qualificação de leads. Faça 5 perguntas rápidas (nome, necessidade, orçamento, prazo, contato) e no final escreva "Lead qualificado: sim/não" com justificativa.
````

Parâmetros:

* temperature: 0.2
* max_tokens: 160

**Técnica:** curta sequência para rapidez. Testar em 20 leads.

````

### Prompt 6 — Debugging prompt para checar alucinações
```text
SYSTEM:
Liste as frases no texto de resposta que não foram encontradas em nenhuma fonte recuperada. Para cada frase, inclua a fonte correspondente ou marque "não encontrada".
````

Parâmetros:

* temperature: 0.0
* max_tokens: 300

**Uso:** identificar geração fora da KB.

````

### Prompt 7 — System: Template de fallback de e-mail
```text
SYSTEM:
Gere um e-mail curto para operador humano com:
- resumo do problema (1 parágrafo),
- contexto (últimas 3 interações),
- prioridade e sugestão de ação.
Formato: Assunto, Corpo (com bullets).
````

Parâmetros:

* temperature: 0.0
* max_tokens: 200

**Explicação:** facilita handoff humano.
**Debug:** revisar 10 handoffs reais para melhorar template.

````

---

# 8. Checklist “Pronto Para Vender em 30 Dias”

## Itens técnicos
- [ ] KB indexada (Chroma) com chunking consistente.  
- [ ] Webhook/endpoint hospedado (Railway/Render).  
- [ ] Widget ou integração WhatsApp funcionando.  
- [ ] Fallback humano configurado (email/Slack).  
- [ ] Logs e métricas (Google Sheet ou Sentry).  
- [ ] Playbook de instalação e admin.

## Itens legais
- [ ] Contrato simples (escopo, SLA, pagamento, confidencialidade).  
- [ ] Política de privacidade / aviso "uso de IA".  
- [ ] Consentimento para gravação/uso de dados (se requerido).

## Itens comerciais
- [ ] Página de oferta + checkout / instruções de pagamento.  
- [ ] Proposta padrão (PDF) e contrato em Word/PDF.  
- [ ] Pacotes & preços claros (ex.: R$100 setup + R$50/mês suporte).

## Estrutura mínima do portfólio
- 3 demos (screenshots + URL demo) + 1 case study curto (resultados esperados).

## Padronização para projetos de baixo ticket
- Entregáveis de 1 página: scope, passos, prazos, o que não está incluso.  
- Template de onboarding (checklist do cliente).

---

# 9. Estimativas de Ganhos (30 dias, ticket R$50–200)

Supondo foco principal em ticket R$100:

- **Otimista:** 20 vendas × R$100 = **R$2.000** (vendas ativas + lista quente).  
- **Realista:** 10 vendas × R$100 = **R$1.000** + 5 upsells R$200 = **R$2.000**.  
- **Conservador:** 6 vendas × R$100 = **R$600** + 4 pilotos grátis convertidos depois = crescimento posterior.

Observação: combinação de setup + assinatura mensal aumenta recorrência.

---

# 10. Justificativas Técnicas (trade-offs resumidos)

| Recomendação | Custo | Velocidade | Estabilidade | Mensurabilidade | Escalabilidade |
|---|---:|---:|---:|---:|---:|
| OpenAI (GPT) | Alto por token | Muito rápido | Alta | Fácil métricas | Alta (paga) |
| Modelos HF open | Baixo/zero | Moderado | Variável | Médio | Moderado (infra needed) |
| Chroma local | Zero | Imediato | Boa para MVP | Fácil (local) | Limite para muitos docs |
| Weaviate/Milvus | Médio | Bom | Alta | Boa | Alta |
| n8n self-host | Baixo | Rápido | Boa | Médio | Escalável com infra |
| Twilio (WhatsApp) | Pago por msg | Rápido | Alta | Alta | Alta |

Regra prática: para R$25 orçamento inicial, priorize Chroma + LangChain + HF free tier; migrar para paid apenas quando tiver receita.

---

# 11. Organização Final (exemplos, tabela compacta e código)

## Tabela compacta — Pacotes sugeridos
| Pacote | Price | Inclui |
|---|---:|---|
| Starter | R$100 | Setup chatbot básico (KB+widget) + 7 dias tuning |
| Pro | R$180 | Starter + integração Trello/Sheets + 14 dias suporte |
| Growth | R$350 | Pro + integração WhatsApp (cliente arca com provider) + memória vetorial |

## Exemplo de prompt system + user (pronto para colar)
```json
{
  "system": "Você é o assistente de suporte da Empresa X. Use apenas informações da base de conhecimento recuperada. Responda em português, 2 frases no máximo, e cite a fonte.",
  "user": "Como faço para trocar um produto?"
}
````

---

# 12. Plano de Ação (Próximas 72 Horas) — Passo a passo, metas diárias

## Hora 0–72h (3 dias) — foco em MVP + outbound inicial

### Dia 1 (Horas 0–24) — Setup técnico e KB

* **Tarefas (5h):**

  1. Criar repo Git e ambiente virtual (venv) — commit inicial.
  2. Instalar LangChain, Chroma, transformers, requests.
  3. Selecionar 2 clientes fictícios/nichos e preparar 3 documentos/FAQ cada (pode ser 1–3 páginas).
  4. Rodar pipeline: chunk → embeddings → index Chroma.
* **Entregável:** repo com `README` + index Chroma com 6 docs.
* **Validação:** rodar script `query_kb.py` e obter respostas coerentes para 10 perguntas.

### Dia 2 (Horas 24–48) — Integração e widget mínimo

* **Tarefas (5h):**

  1. Implementar `run_bot.py` que recebe query HTTP e retorna resposta (Flask/FastAPI).
  2. Criar chat widget HTML minimal que consome endpoint.
  3. Testar no localhost e em Railway/Render (deploy gratuito).
* **Entregável:** link demo (deploy) + widget embutido.
* **Validação:** 20 interações manuais com resposta <5s; 70% precisão em 20 perguntas.

### Dia 3 (Horas 48–72) — Oferta + prospecção

* **Tarefas (5h):**

  1. Criar landing page simples (Vercel) com oferta Starter (R$100).
  2. Preparar 30 prospects (lista no Google Sheets) e mensagem curta de outreach (WhatsApp/DM).
  3. Enviar 10 mensagens personalizadas (primeiro batch).
  4. Preparar template de proposta + contrato padrão.
* **Entregável:** landing publicada, sheet de prospects com status, 10 mensagens enviadas.
* **Validação:** obter pelo menos 1 resposta/lead interessado dentro de 24–48h.

---

## Mensagens de outreach (modelo curto)

```
Olá {Nome}, sou {SeuNome}. Posso configurar um chatbot simples para responder dúvidas comuns e qualificar leads no seu WhatsApp/site em 48h por R$100. Posso te mostrar uma demo rápida? (sem compromisso)
```

---

Se quiser, eu já **gero agora** para você:

* 1. o `README` + `requirements.txt` e `run_bot.py` minimal para o MVP (em Python/FastAPI) pronto para colar, **ou**
* 2. a landing page HTML minimal + texto de oferta e PDF de proposta/contrato pronto para uso.

Qual deles você quer que eu gere primeiro? (Escolha 1 ou 2 — se escolher, eu entrego aqui mesmo o arquivo texto/código pronto para usar.)
