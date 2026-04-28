🧨 1. app.listen dentro do app.js (ANTI-PATTERN GRAVE)

app.listen(3000, () => console.log("API rodando na porta 3000"))

❌ Problema:

Quebra testes com cypress

Dificulta mock/test isolado

✅ Futura Correção:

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

✅ Futura Correção:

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

✅ Futura Correção:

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

✅ Futura Correção:

res.status(201).json(order)

-----------------------------------------------------------------------------------------------------------------

🧨 5. Erros retornam texto puro (quebra contrato)

res.status(400).send(e.message)

❌ Problema:

Swagger espera JSON

Testes quebram (application/json)

✅ Futura Correção:

res.status(400).json({ error: e.message })

-----------------------------------------------------------------------------------------------------------------
🧨 6. Falta de validação de input (BUG CRÍTICO)

createOrder(req.body.amount, req.body.description)

❌ Problema:

aceita:

amount undefined

amount negativo

description vazia

✅ Futura Correção:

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

✅ Futura Correção:

401:
  description: Não autorizado

-----------------------------------------------------------------------------------------------------------------
🧨 9. GET /orders/{id} retornando string (quebra contrato)

Controller:

if (!order) {

  return res.status(404).send("Pedido não encontrado")

}

❌ Problema:

retorna string

não segue padrão JSON

✅ Futura Correção:

Padronizar resposta em JSON

return res.status(404).json({
  error: "ORDER_NOT_FOUND",
  message: "Pedido não encontrado"
})

-----------------------------------------------------------------------------------------------------------------

🧨 10. Endpoint /orders duplicado no Swagger

Você tem dois blocos:

/orders:
  post:

❌ Problema:

swagger-jsdoc pode sobrescrever

comportamento imprevisível

✅ Futura Correção:

Deixar UM ÚNICO BLOCO por path + método

Exemplo correto:

/**
 * @swagger
 
 * /orders:
 
 *   post:
 
 *    summary: Criar pedido
 
 *    tags: [Orders]
 
 *   get:
 
 *    summary: Listar pedidos
 
 *    tags: [Orders]
 
 */

-----------------------------------------------------------------------------------------------------------------
🧨 11. Fluxo de negócio não protegido contra concorrência

Ex:

order.status = "CHECKOUT"

❌ Problema:

não há lock

pode haver race condition

✅ Futura Correção simples (já melhora muito)

Adicionar validação + trava lógica:

function checkout(order) {
  if (!order) throw new Error("ORDER_NOT_FOUND")

  if (order.status !== "CREATED") {
    throw new Error("INVALID_STATE_TRANSITION")
  }

  order.status = "CHECKOUT"
}

💡 Melhor ainda (nível empresa)

Adicionar campo de versão:

order.version = (order.version || 0) + 1

-----------------------------------------------------------------------------------------------------------------
🧨 12. Banco em memória (limitação de teste)

let orders = []

❌ Problema:

não reseta entre testes

dependência entre cenários

✅ Futura Correção (essencial para QA)

Adicionar função de reset:

function resetOrders() {
  orders = []
  idCounter = 1
}

Exportar:

module.exports = {
  createOrder,
  getOrders,
  getOrderById,
  resetOrders
}

beforeEach(() => {
  const db = require("../src/db/database")
  db.resetOrders()
})

-----------------------------------------------------------------------------------------------------------------
🧨 13. Endpoint de refund não valida estado no Swagger

Você valida no código:

if (order.status !== "CANCELLED")

❌ Problema:

Swagger não reflete isso

✅ Futura Correção:
/**
 * @swagger
 * /refunds/{id}:
 *   post:
 *     summary: Reembolsar pedido
 *     description: Só pode reembolsar pedidos com status CANCELLED
 *     tags: [Refunds]
 */
💡 Melhor ainda:
400:
  description: Regra de negócio inválida
  content:
    application/json:
      schema:
        type: object
        properties:
          error:
            type: string
            example: INVALID_STATE_TRANSITION


-----------------------------------------------------------------------------------------------------------------
🧨 14. Falta de exemplos de erro no Swagger

Hoje só tem:

200:

❌ Problema:

contract test não cobre erro

documentação incompleta

✅ Futura Correção completa:

responses:

  200:

    description: Sucesso

  400:

    description: Erro de validação

    content:

      application/json:

        schema:

          type: object

          properties:

            error:

              type: string

              example: INVALID_STATE

  404:

    description: Pedido não encontrado

    content:

      application/json:

        schema:

          type: object

          properties:

            error:

              type: string

              example: ORDER_NOT_FOUND

-----------------------------------------------------------------------------------------------------------------

🧨 15. Auth middleware não documentado corretamente

Você usa:

security:
  - bearerAuth: []

Mas não documenta respostas:

401

403

✅ Futura Correção:
responses:
  200:
    description: OK
  401:
    description: Token inválido ou ausente
  403:
    description: Acesso negado
💡 Melhor ainda:
401:
  description: Não autorizado
  content:
    application/json:
      schema:
        type: object
        properties:
          error:
            type: string
            example: UNAUTHORIZED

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
