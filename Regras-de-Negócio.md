# 📘 Regras de Negócio — E-commerce API (Pedidos & Pagamentos)

## 🎯 Objetivo

Este documento descreve as regras de negócio da API de pedidos, incluindo o fluxo completo de criação, pagamento, cancelamento e reembolso.

---

# 🧾 Entidade: Order

## Estrutura

```json
{
  "id": 1,
  "amount": 100,
  "description": "Compra de notebook",
  "status": "CREATED"
}
```

## Status possíveis

* `CREATED`
* `CHECKOUT`
* `PAID`
* `CANCELLED`
* `REFUNDED`

---

# 🔄 Fluxo de Estados do Pedido

```text
CREATED → CHECKOUT → PAID → CANCELLED → REFUNDED
```

---

# 📌 Regras de Negócio

## 1. Criação de Pedido

**Endpoint:** `POST /orders`

### Regras:

* O pedido é criado com status inicial `CREATED`
* `amount` e `description` são obrigatórios (validação implícita)
* Um `id` único é gerado automaticamente

---

## 2. Checkout do Pedido

**Endpoint:** `POST /orders/checkout/{id}`

### Regras:

* O pedido deve existir
* O status deve ser `CREATED`

### Resultado:

* Status alterado para `CHECKOUT`

### Erros:

* `Pedido não encontrado`
* `Pedido não pode ir para checkout`

---

## 3. Pagamento do Pedido

**Endpoint:** `POST /orders/payments/{id}`

### Regras:

* O pedido deve existir
* O status deve ser `CHECKOUT`

### Resultado:

* Status alterado para `PAID`

### Erros:

* `Pedido não encontrado`
* `Pedido Não está em checkout`

---

## 4. Cancelamento do Pedido

**Endpoint:** `POST /orders/{id}/cancel`

### Regras:

* O pedido deve existir
* O status deve ser `PAID`

### Resultado:

* Status alterado para `CANCELLED`

### Erros:

* `Pedido não encontrado`
* `Para Cancelar é preciso que o pedido esteja Pago`

---

## 5. Reembolso do Pedido

**Endpoint:** `POST /refunds/{id}`

### Regras:

* O pedido deve existir
* O status deve ser `CANCELLED`

### Resultado:

* Status alterado para `REFUNDED`

### Erros:

* `Pedido não encontrado`
* `Pedido Precisa estar cancelado`

---

# 🔐 Autenticação

## Tipo:

* JWT (Bearer Token)

## Regras:

* Todos os endpoints (exceto login) exigem autenticação
* Token deve ser enviado no header:

```
Authorization: Bearer {token}
```

---

# 📋 Consulta de Pedidos

## Listar pedidos

**GET /orders**

### Regras:

* Retorna todos os pedidos cadastrados

---

## Buscar pedido por ID

**GET /orders/{id}**

### Regras:

* Retorna pedido específico
* Caso não exista → 404

---

# ⚠️ Regras Gerais do Sistema

## Consistência de Estado

* Não é permitido pular etapas do fluxo
* Cada transição de status é validada

## Integridade

* Todas as operações validam a existência do pedido

## Erros

* Regras violadas retornam HTTP 400
* Pedido inexistente pode retornar 400 ou 404 dependendo do endpoint

---

# 🧪 Impacto em Testes (QA)

## Testes obrigatórios

* Fluxo feliz completo
* Transições inválidas
* Pedido inexistente
* Autenticação obrigatória

## Exemplos críticos

* Não permitir pagamento sem checkout
* Não permitir cancelamento sem pagamento
* Não permitir reembolso sem cancelamento

---

# 🚀 Observações Técnicas

* Banco de dados em memória (array)
* IDs incrementais
* Sem persistência entre execuções
* Ideal para testes e simulações

---

# 📌 Melhorias Futuras

* Validação de payload (ex: Joi / Zod)
* Persistência em banco real
* Status codes mais consistentes (400 vs 404)
* Idempotência em operações críticas
* Logs estruturados

---

# 🧠 Conclusão

A API segue um modelo de máquina de estados simples e controlada, garantindo:

* previsibilidade
* rastreabilidade
* facilidade de automação de testes

---
