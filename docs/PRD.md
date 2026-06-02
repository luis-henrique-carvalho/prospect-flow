# PRD — LeadOS

## Visão Geral

LeadOS é uma plataforma interna AI-first criada para automatizar a prospecção, qualificação, análise e conversão de leads de negócios locais e profissionais liberais.

O sistema utiliza Google Maps, Instagram e websites públicos como fontes de dados para identificar oportunidades comerciais automaticamente, gerar recomendações de produtos digitais e auxiliar o processo de venda via WhatsApp usando IA.

O objetivo principal é transformar uma operação individual em uma máquina de aquisição e entrega de serviços digitais altamente escalável.

---

# Problema

Pequenos negócios possuem presença digital extremamente fraca:

- ausência de website;
- Google Maps desatualizado;
- baixa conversão;
- branding ruim;
- ausência de SEO local;
- Instagram sem estratégia;
- falta de automação.

Agências tradicionais possuem:

- prospecção manual;
- baixa produtividade;
- dificuldade de escalar;
- alto custo operacional;
- baixa padronização.

---

# Objetivo do Produto

Construir uma ferramenta interna que:

- encontre oportunidades automaticamente;
- analise maturidade digital;
- recomende produtos;
- gere pitches personalizados;
- ajude na comunicação via WhatsApp;
- acelere a entrega usando IA.

---

# Objetivos do MVP

## Objetivos principais

- importar leads automaticamente;
- analisar presença digital com IA;
- gerar lead score;
- recomendar produtos;
- gerar pitch comercial;
- integrar WhatsApp;
- criar CRM interno simples.

---

# Não Objetivos (MVP)

O MVP NÃO terá:

- multi-tenant;
- billing;
- onboarding externo;
- painel para clientes;
- automações 100% autônomas;
- geração automática completa de websites;
- sistema de pagamento;
- SaaS público.

---

# Público Alvo

## Negócios locais

- restaurantes;
- oficinas;
- clínicas;
- salões;
- lojas;
- academias;
- mercados;
- gás.

---

## Profissionais liberais

- psicólogos;
- dentistas;
- nutricionistas;
- personal trainers;
- advogados;
- esteticistas.

---

# Stack Técnica

## Frontend + Backend

- Next.js
- TypeScript
- Server Actions
- TailwindCSS
- shadcn/ui

---

## Banco de Dados

- PostgreSQL
- Drizzle ORM

---

## Workflows

- Inngest

---

## IA

- OpenAI
- Claude

---

## Comunicação

- WhatsApp Cloud API

---

# Arquitetura Geral

```txt
Google Maps API
↓
Lead Ingestion
↓
Enrichment
↓
AI Analysis
↓
Lead Scoring
↓
Opportunity Detection
↓
Product Matching
↓
Pitch Generation
↓
WhatsApp Outreach
↓
CRM Pipeline
↓
Production Workflow
```

---

# Funcionalidades

# 1. Ingestão de Leads

## Descrição

Importar empresas automaticamente via Google Places API.

---

## Dados coletados

- nome;
- categoria;
- telefone;
- website;
- endereço;
- reviews;
- rating;
- fotos;
- localização.

---

## Requisitos

### Funcionais

- importar empresas por categoria;
- importar empresas por cidade;
- evitar duplicidade;
- salvar histórico de importação.

### Não Funcionais

- processamento assíncrono;
- retries automáticos;
- idempotência.

---

# 2. Enriquecimento de Dados

## Descrição

Complementar dados do lead.

---

## Fontes

- Instagram;
- website;
- Google Maps.

---

## Dados analisados

- presença de WhatsApp;
- branding;
- CTA;
- SEO;
- mobile responsiveness;
- presença de catálogo;
- links sociais.

---

# 3. Análise com IA

## Objetivo

Avaliar maturidade digital do lead.

---

## Outputs esperados

```json
{
  "digital_maturity_score": 72,
  "website_quality_score": 40,
  "seo_score": 25,
  "branding_score": 80,
  "opportunities": ["landing-page", "seo-local"]
}
```

---

# 4. Lead Scoring

## Objetivo

Priorizar leads com maior chance de conversão.

---

## Regras iniciais

| Critério        | Pontuação |
| --------------- | --------- |
| Sem site        | +30       |
| Instagram ativo | +40       |
| Poucas reviews  | +10       |
| SEO ruim        | +20       |
| Sem CTA         | +15       |

---

# 5. Catálogo de Produtos

## Produtos iniciais

- landing page;
- website institucional;
- catálogo online;
- SEO local;
- automação WhatsApp;
- Google Maps optimization;
- páginas de agendamento.

---

# 6. Match Automático de Produtos

## Objetivo

Relacionar problemas encontrados com produtos adequados.

---

## Exemplo

| Problema          | Produto            |
| ----------------- | ------------------ |
| Sem site          | Landing page       |
| Google ruim       | SEO local          |
| Sem catálogo      | Catálogo online    |
| Poucas avaliações | Sistema de reviews |

---

# 7. IA Comercial

## Objetivo

Gerar mensagens comerciais contextualizadas.

---

## Outputs

- mensagens WhatsApp;
- follow-ups;
- propostas;
- auditorias rápidas;
- respostas sugeridas.

---

# 8. Integração WhatsApp

## Fluxo

```txt
Mensagem enviada
↓
Cliente responde
↓
Webhook recebe evento
↓
Mensagem salva
↓
IA analisa contexto
↓
IA sugere resposta
↓
Usuário aprova
↓
Mensagem enviada
```

---

## Requisitos

### Funcionais

- enviar mensagens;
- receber mensagens;
- salvar histórico;
- visualizar conversa;
- gerar respostas com IA.

### Não Funcionais

- webhooks resilientes;
- retries;
- auditoria de mensagens.

---

# 9. CRM Interno

## Funcionalidades

- Kanban;
- pipeline;
- status do lead;
- histórico;
- notas;
- follow-up.

---

## Status iniciais

- new_lead;
- contacted;
- replied;
- interested;
- proposal_sent;
- closed;
- lost.

---

# 10. Produção Assistida por IA

## Objetivo

Acelerar entrega dos projetos.

---

## Estratégia

- templates reutilizáveis;
- geração de copy;
- geração de estrutura;
- refinamento manual.

---

# Workflows Inngest

## Workflows iniciais

### lead/imported

- enriquecimento;
- análise IA;
- score.

---

### lead/analyzed

- detectar oportunidades;
- recomendar produtos.

---

### outreach/requested

- gerar pitch;
- gerar mensagem.

---

### whatsapp/message.received

- analisar contexto;
- sugerir resposta;
- atualizar pipeline.

---

# Métricas do MVP

## Comerciais

- quantidade de leads importados;
- quantidade de mensagens enviadas;
- taxa de resposta;
- taxa de conversão;
- ticket médio.

---

## Operacionais

- tempo de análise;
- tempo de geração de pitch;
- tempo de entrega;
- custo por lead.

---

# Roadmap Inicial

## Fase 1

- ingestão de leads;
- CRM básico;
- IA de análise;
- lead scoring.

---

## Fase 2

- integração WhatsApp;
- IA comercial;
- geração de pitches.

---

## Fase 3

- produção assistida por IA;
- templates;
- automações avançadas.

---

# Visão de Longo Prazo

Construir uma operação AI-native especializada em aquisição, análise e conversão de negócios locais, utilizando IA para aumentar drasticamente escala operacional, produtividade e capacidade de entrega.
