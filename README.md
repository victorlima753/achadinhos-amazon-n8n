# 🛒 Achadinhos Tech — Automação Amazon → WhatsApp

> Pipeline completo de scraping, curadoria com IA e envio automático de ofertas de tecnologia da Amazon para grupos de WhatsApp.

---

## 📌 Visão Geral

Sistema de automação em **3 workflows n8n** que coleta produtos em promoção na Amazon Brasil, gera links de afiliado, cria legendas com IA e distribui automaticamente para grupos de WhatsApp. Todo o pipeline roda de forma autônoma com agendamento, gestão de sessão/cookies e controle de duplicatas.

---

## ⚙️ Arquitetura — 3 Workflows em Pipeline

```
┌─────────────────────────────────────────────────────────┐
│  WORKFLOW 1: Amazon Coletar Link                        │
│  Schedule Trigger (agendado)                            │
│       ↓                                                 │
│  Validar/Renovar Cookies Amazon (Redis + Puppeteer)     │
│       ↓                                                 │
│  Gerar fontes Amazon (URLs por categoria)               │
│       ↓                                                 │
│  Loop Fontes → Jina AI (leitura) → Extrair ASINs       │
│       ↓                                                 │
│  Loop Produtos → Puppeteer (scraping detalhado)         │
│       ↓                                                 │
│  AI Agent → Normalizar produto                          │
│       ↓                                                 │
│  Google Sheets (salvar produtos coletados)              │
└─────────────────────────────────────────────────────────┘
              ↓ (trigger por nova linha no Sheets)
┌─────────────────────────────────────────────────────────┐
│  WORKFLOW 2: Amazon Gerar Link                          │
│  Google Sheets Trigger                                  │
│       ↓                                                 │
│  Filtrar links pendentes (sem afiliado)                 │
│       ↓                                                 │
│  Get Cookies (Redis)                                    │
│       ↓                                                 │
│  Preparar URL afiliada (tag de afiliado)                │
│       ↓                                                 │
│  Encurtar via SiteStripe Amazon                         │
│       ↓                                                 │
│  Resolver link final + Atualizar Sheets                 │
└─────────────────────────────────────────────────────────┘
              ↓ (agendado: 10h diariamente)
┌─────────────────────────────────────────────────────────┐
│  WORKFLOW 3: AF Amazon Enviar Links                     │
│  Schedule Trigger (10:00)                               │
│       ↓                                                 │
│  Buscar ofertas não enviadas (Sheets)                   │
│       ↓                                                 │
│  Loop Promoções                                         │
│       ↓                                                 │
│  AI Agent → Gerar legenda (preço, desconto, cupom)      │
│       ↓                                                 │
│  Evolution API → Enviar imagem + legenda no WhatsApp    │
│       ↓                                                 │
│  Marcar como enviado + Apagar linhas inválidas          │
└─────────────────────────────────────────────────────────┘
```

---

## 🧠 Destaques Técnicos

### Gestão de sessão com Redis + Puppeteer
O workflow valida os cookies da Amazon antes de cada execução. Se os cookies expiraram, renova via Puppeteer (browser headless) e persiste no Redis — garantindo scraping autenticado contínuo sem intervenção manual.

### Scraping em duas camadas
1. **Jina AI** para leitura rápida das páginas de listagem (extração de ASINs)
2. **Puppeteer** para scraping detalhado de cada produto (preço, imagem, desconto, cupom)

### Normalização com AI Agent
O agente de IA normaliza os dados brutos do scraping — padronizando formatos de preço, calculando percentual de desconto e identificando cupons válidos.

### Links de afiliado automatizados
Geração automática de URL de afiliado via SiteStripe da Amazon com encurtamento do link — sem necessidade de acessar o painel de afiliados manualmente.

### Curadoria e legenda com IA
O AI Agent analisa cada oferta e gera uma legenda otimizada para grupos de WhatsApp, com preço, desconto percentual, cupom ativo e CTA de compra.

---

## 🛠️ Stack Técnica

| Componente | Tecnologia |
|------------|-----------|
| Orquestração | n8n |
| Scraping | Puppeteer (headless browser) |
| Leitura de páginas | Jina AI |
| Sessão/Cookies | Redis |
| Normalização | AI Agent (LangChain n8n) |
| Armazenamento | Google Sheets |
| Afiliados | Amazon SiteStripe API |
| WhatsApp | Evolution API |
| Trigger coleta | Schedule (agendado) |
| Trigger geração de link | Google Sheets Trigger |
| Trigger envio | Schedule (10h diário) |

---

## 📋 Funcionalidades

- ✅ Coleta automática agendada de produtos em promoção
- ✅ Validação e renovação de cookies de sessão da Amazon
- ✅ Extração de ASINs em bulk via Jina AI
- ✅ Scraping detalhado com Puppeteer (preço, imagem, cupom)
- ✅ Normalização de dados com AI Agent
- ✅ Geração automática de link de afiliado via SiteStripe
- ✅ Legenda gerada por IA (preço + desconto + cupom + CTA)
- ✅ Envio de imagem + texto para grupo de WhatsApp
- ✅ Controle de duplicatas (marca enviados no Sheets)
- ✅ Limpeza automática de linhas inválidas

---

## 📁 Arquivos
```
Amazon Coletar link.json   — Workflow 1: scraping e coleta
Amazon Gerar Link.json     — Workflow 2: geração de link afiliado
AF Amazon enviar links.json — Workflow 3: envio para WhatsApp
```

---

*Projeto desenvolvido para o canal de ofertas tech @techsouls.ofertas*
