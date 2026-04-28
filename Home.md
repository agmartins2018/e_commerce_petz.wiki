# 🚀 QA Automation API – E-commerce Orders

---

## 🎯 Objetivo

Desenvolver uma solução completa de **API para gerenciamento de pedidos de e-commerce**, integrada com um fluxo de automação de testes robusto, contemplando:

* Autenticação via JWT
* Criação e gestão de pedidos
* Fluxo de checkout, pagamento, cancelamento e reembolso
* Documentação via Swagger (OpenAPI)
* Testes automatizados (E2E + Contract Testing)

O objetivo principal é demonstrar uma abordagem moderna de **Quality Engineering**, unindo desenvolvimento + testes + documentação como um único produto.

---

## 📌 Contexto e Motivação

No cenário atual de desenvolvimento de software, APIs são o núcleo de sistemas distribuídos. No entanto, muitos projetos sofrem com:

* Falta de validação de contrato (Swagger desatualizado)
* Testes frágeis ou inexistentes
* Falta de padronização de estados de negócio
* Baixa confiabilidade em deploys

Este projeto nasce para resolver esses problemas, criando uma base sólida que integra:

* **Documentação viva (Swagger)**
* **Validação automática de contrato**
* **Testes E2E com fluxo real de negócio**
* **Boas práticas de arquitetura**

---

## 💡 Ideia do Projeto Inovador

A proposta é construir um **mini ecossistema de QA inteligente**, inspirado em conceitos modernos como:

* “MCP (Model Context Protocol) aplicado a QA”
* Testes orientados por contrato
* Automação baseada em comportamento da API

A API simula um fluxo real de e-commerce:

1. Usuário faz login
2. Cria pedido
3. Realiza checkout
4. Efetua pagamento
5. Cancela pedido
6. Solicita reembolso

Tudo isso validado automaticamente por:

* Cypress (E2E)
* Jest + Contract Testing (Swagger)

---

## ⚙️ Aspecto Técnico

### 🧩 Arquitetura

* **Node.js + Express**
* Estrutura em camadas:

  * Routes
  * Controllers
  * Services
  * Database (in-memory)

---

### 🔐 Autenticação

* JWT (JSON Web Token)
* Middleware de proteção de rotas
* Endpoint `/auth/login`

---

### 📦 Domínio de Pedidos

Estados possíveis do pedido:

```text
CREATED → CHECKOUT → PAID → CANCELLED → REFUNDED
```

Regras de negócio:

* Só pode pagar após checkout
* Só pode cancelar após pagamento
* Só pode reembolsar após cancelamento

---

### 📄 Documentação

* Swagger (OpenAPI 3.0)
* Schemas reutilizáveis (`components.schemas`)
* Segurança com `bearerAuth`

---

### 🧪 Testes Automatizados

#### ✔ Cypress (E2E)

* Fluxo completo do pedido
* Testes reais contra API
* Validação de status e comportamento

#### ✔ Jest (Contract Testing)

* Validação contra Swagger
* Garantia de integridade do contrato
* Prevenção de breaking changes

---

### 🔄 Fluxo validado

```text
POST /auth/login
POST /orders
POST /orders/checkout/:id
POST /orders/payments/:id
POST /orders/:id/cancel
POST /refunds/:id
```

---

## 🚀 Inovação

O diferencial do projeto está na combinação de:

### 🔥 1. Contract Testing integrado ao Swagger

* Evita divergência entre documentação e código
* Detecta erros automaticamente

---

### 🔥 2. Abordagem QA First

* Testes não são “depois”
* São parte do design da API

---

### 🔥 3. Simulação real de negócio

* Fluxo completo de e-commerce
* Estados e validações consistentes

---

### 🔥 4. Estrutura pronta para CI/CD

* Fácil integração com pipelines
* Possibilidade de validação automática em deploy

---

## 💰 Valor de Mercado

Este tipo de solução tem alto valor no mercado por:

### 📈 1. Redução de bugs em produção

* Contratos garantidos
* Testes automatizados robustos

---

### 📈 2. Aumento da confiança em deploys

* APIs validadas automaticamente
* Menor risco de regressão

---

### 📈 3. Escalabilidade

* Estrutura pronta para crescer
* Fácil adição de novos endpoints

---

### 📈 4. Alinhamento com mercado internacional

Este projeto demonstra habilidades valorizadas globalmente:

* QA Automation Engineer
* SDET (Software Development Engineer in Test)
* Backend + Testing Integration

---

## 🧠 Conclusão

Este projeto vai além de uma simples API.

Ele representa uma abordagem moderna de engenharia de software onde:

* Código
* Testes
* Documentação

são tratados como um único ecossistema confiável, escalável e pronto para produção.

---

