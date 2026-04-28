📌 Visão Geral

Este documento descreve os principais prompts utilizados para construção de:

* API Node.js (Express)
* Autenticação JWT
* Swagger (OpenAPI)
* Fluxo de pedidos (Order lifecycle)
* Testes automatizados (Cypress + Jest)
* Contract testing

---

## 🧠 1. Prompt – Criação da API base
Crie uma API de e-commerce em Node.js com Express contendo:
- autenticação com JWT
- endpoints de pedidos (orders)
- fluxo de checkout, pagamento, cancelamento e reembolso
- estrutura em controllers, services e routes

---

## 🔐 2. Prompt – Autenticação JWT
Implemente autenticação JWT com endpoint /auth/login,
retornando um token válido para username "admin" e password "123"

---

## 📦 3. Prompt – Fluxo de pedidos
Construa uma API onde por meio da geração de pedidos é possível:
- criar pedido
- fazer checkout
- realizar pagamento
- cancelar pedido
- realizar reembolso
com validação de estados

---

## 🧩 4. Prompt – Estrutura estilo projeto GitHub
Transforme a API em um projeto completo com:
- separação em controllers, services, routes
- organização em pastas
- padrão de mercado

---

## 📑 5. Prompt – Swagger (OpenAPI)
Adicione documentação Swagger completa com:
- endpoints de orders, auth e refunds
- schemas reutilizáveis (components.schemas)
- autenticação bearerAuth (JWT)

---

## 🧾 6. Prompt – Schema reutilizável
Me mostre um Swagger completo com schema de Order reutilizável usando components.schemas

---

## 🧪 7. Prompt – Contract Testing
Validar automaticamente se a API segue o Swagger utilizando Jest

---

## ⚠️ 8. Prompt – Correção de erros Swagger
args.responses must be an Object
TypeError: Cannot read properties of undefined (reading 'application/json')
can't resolve reference #/components/schemas/Order

👉 Resultado:

* Correção de responses
* Ajuste de $ref
* Garantia de schema válido

--- 

🔍 9. Prompt – Debug Swagger
TypeError: Cannot convert undefined or null to object

👉 Resultado:

* Identificação de paths undefined
* Correção de apis com path.join
* Validação do Swagger antes do uso

---

## ⚙️ 10. Prompt – Cypress (API Testing)
Monte uma automação de testes utilizando Cypress para essa API

👉 Resultado:

Login automático
Teste de fluxo completo (order lifecycle)
Uso de token JWT
Estrutura de testes E2E

---

## 🧪 11. Prompt – Contract Test com Jest
Quais arquivos são necessários para criar um teste de contrato com Jest?
Crie um teste de contrato com Jest baseado na minha API

👉 Resultado:

* Integração com Swagger
* Validação de response
* Testes automatizados de contrato

---

## 🧠 12. Prompt – Debug Jest

TypeError: jestOpenAPI is not a function
Your test suite must contain at least one test

👉 Resultado:

Correção de setup do Jest
Configuração correta do jest-openapi

🔄 13. Prompt – Evolução do fluxo
Adicione endpoints GET para listar pedidos e buscar por ID

---

## 🧪 14. Prompt – Erros de negócio
Pedido não pode ir para checkout
Pedido inválido

👉 Resultado:

Correção de uso de getOrderById
Ajuste de fluxo de estados

---

## 🧩 15. Prompt – Integração com Robot Framework (MCP)
mcp + robotframework + testes automatizados

👉 Resultado:

Ideia de mini framework QA
Integração IA + automação

---

## 🚀 Conclusão

Este projeto foi construído utilizando prompts iterativos com foco em:

* Arquitetura de API
* Boas práticas de QA
* Testes automatizados (E2E + Contract)
* Debug de problemas reais
* Evolução incremental