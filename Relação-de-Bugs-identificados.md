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