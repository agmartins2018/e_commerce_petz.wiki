🧨 1. app.listen dentro do app.js (ANTI-PATTERN GRAVE)

app.listen(3000, () => console.log("API rodando na porta 3000"))

❌ Problema:

Quebra testes com supertest

Pode subir múltiplos servidores no Jest

Dificulta mock/test isolado

✅ Correção:

Criar server.js

const app = require("./app")

app.listen(3000, () => console.log("API rodando"))

-----------------------------------------------------------------------------------------------------------------
🧨 2. Swagger carregado depois do export (ordem errada)

module.exports = app

app.listen(...)

app.use("/docs", swaggerUi.serve, swaggerUi.setup(swaggerSpec))

❌ Problema:

Middleware Swagger pode não ser aplicado corretamente

Ordem inconsistente

✅ Correção:

app.use("/docs", swaggerUi.serve, swaggerUi.setup(swaggerSpec))

module.exports = app

-----------------------------------------------------------------------------------------------------------------

🧨 3. Falta de required no schema (BUG DE CONTRATO)

Pedidos:

  type: object
  properties:

❌ Problema:

API pode retornar objeto incompleto

Contract test não valida obrigatoriedade

✅ Correção:

required:

  - id

  - amount

  - description

  - status
-----------------------------------------------------------------------------------------------------------------

🧨 4. Status HTTP incorreto (BUG FUNCIONAL)

❌ Exemplo:
res.json(order)

👉 sempre retorna 200, mesmo em criação

✅ Correção:

res.status(201).json(order)

-----------------------------------------------------------------------------------------------------------------

🧨 5. Erros retornam texto puro (quebra contrato)

res.status(400).send(e.message)

❌ Problema:

Swagger espera JSON

Testes quebram (application/json)

✅ Correção:

res.status(400).json({ error: e.message })

-----------------------------------------------------------------------------------------------------------------
🧨 6. Falta de validação de input (BUG CRÍTICO)

createOrder(req.body.amount, req.body.description)

❌ Problema:

aceita:

amount undefined

amount negativo

description vazia

✅ Correção:

if (!req.body.amount || req.body.amount <= 0) {

  return res.status(400).json({ error: "Amount inválido" })
}

-----------------------------------------------------------------------------------------------------------------
🧨 7. Inconsistência de mensagens de erro

Você usa:

"Pedido não encontrado"

"Pedido inválido"

❌ Problema:

quebra testes

inconsistência de contrato

✅ Padronizar:

{ error: "ORDER_NOT_FOUND" }

-----------------------------------------------------------------------------------------------------------------
🧨 8. GET /orders não documenta erro 401

Swagger:

responses:
  200:

❌ Problema:

rota exige auth

mas Swagger não documenta 401

✅ Correção:

401:
  description: Não autorizado

-----------------------------------------------------------------------------------------------------------------
🧨 9. GET /orders/{id} não trata erro no service

Controller:

if (!order) {

  return res.status(404).send("Pedido não encontrado")

}

❌ Problema:

retorna string

não segue padrão JSON

-----------------------------------------------------------------------------------------------------------------
🧨 10. Endpoint /orders duplicado no Swagger

Você tem dois blocos:

/orders:
  post:

❌ Problema:

swagger-jsdoc pode sobrescrever

comportamento imprevisível

-----------------------------------------------------------------------------------------------------------------
🧨 11. Fluxo de negócio não protegido contra concorrência

Ex:

order.status = "CHECKOUT"

❌ Problema:

não há lock

pode haver race condition

-----------------------------------------------------------------------------------------------------------------
🧨 12. Banco em memória (limitação de teste)

let orders = []

❌ Problema:

não reseta entre testes

dependência entre cenários

-----------------------------------------------------------------------------------------------------------------
🧨 13. Endpoint de refund não valida estado no Swagger

Você valida no código:

if (order.status !== "CANCELLED")

❌ Problema:

Swagger não reflete isso

-----------------------------------------------------------------------------------------------------------------
🧨 14. Falta de exemplos de erro no Swagger

Hoje só tem:

200:

❌ Problema:

contract test não cobre erro

documentação incompleta

-----------------------------------------------------------------------------------------------------------------
🧨 15. Auth middleware não documentado corretamente

Você usa:

security:
  - bearerAuth: []

Mas não documenta respostas:

401

403

-----------------------------------------------------------------------------------------------------------------
🧠 RESUMO DOS PRINCIPAIS PROBLEMAS</h1>

Tipo | Problema
-- | --

Arquitetura | app.listen no app.js

Swagger | falta de required

Contrato | erro retornando string

API | status HTTP incorreto

QA | falta de validação

Teste | banco não isolado

Documentação | endpoints incompletos

-----------------------------------------------------------------------------------------------------------------

🚀 NÍVEL PROFISSIONAL (O QUE VOCÊ JÁ TEM)</h1>

✔ Fluxo completo (CRUD + estado)

✔ JWT

✔ Swagger

✔ separação controller/service

✔ base perfeita para contract test
