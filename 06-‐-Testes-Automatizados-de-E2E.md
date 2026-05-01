## 📌 Visão Geral

Este projeto utiliza o **Cypress** para validar o fluxo completo da API de e-commerce, incluindo:

* Autenticação (JWT)
* Criação de pedidos
* Checkout
* Pagamento
* Cancelamento
* Reembolso

Os testes seguem abordagem **E2E (End-to-End)**, simulando o comportamento real de um cliente consumindo a API.

---

## 🚀 Tecnologias Utilizadas

* Node.js
* Express
* Cypress
* JWT (autenticação)
* Swagger (documentação da API)

---

## ⚙️ Configuração do Cypress

### Instalação

```bash
npm install cypress --save-dev
```

### Inicialização

```bash
npx cypress open
```

---

## 📁 Estrutura de Testes

```bash
cypress/
 ├── tests/E_commerce/authentication/
 │    ├── auth.cy.js
 ├── tests/e2e/
 │    ├── orders.cy.js
 │    ├── refunds.cy.js
 ├── support/
 │    ├── commands.js
 │    ├── e2e.js
 │
cypress.config.js
```

---

## 🔧 Configuração Base

### `cypress.config.js`

```javascript
const { defineConfig } = require("cypress")

module.exports = defineConfig({
  e2e: {
    baseUrl: "http://localhost:3000"
  }
})
```

---

## 🔐 Autenticação (Custom Command)

### `cypress/support/commands.js`

```javascript
Cypress.Commands.add("login", () => {
  return cy.request({
    method: "POST",
    url: "/auth/login",
    body: {
      username: "admin",
      password: "123"
    }
  }).then((res) => {
    return res.body.token
  })
})
```

---

## 🧪 Teste E2E – Fluxo Completo de Pedido

### `cypress/e2e/orders.cy.js`

```javascript
describe("Fluxo E2E - Orders", () => {
  let token
  let orderId

  before(() => {
    cy.login().then((t) => {
      token = t
    })
  })

  it("Deve criar um pedido", () => {
    cy.request({
      method: "POST",
      url: "/orders",
      headers: {
        Authorization: `Bearer ${token}`
      },
      body: {
        amount: 100,
        description: "Compra de notebook"
      }
    }).then((res) => {
      expect(res.status).to.eq(200)
      expect(res.body).to.have.property("id")
      expect(res.body.status).to.eq("CREATED")

      orderId = res.body.id
    })
  })

  it("Deve realizar checkout", () => {
    cy.request({
      method: "POST",
      url: `/orders/checkout/${orderId}`,
      headers: {
        Authorization: `Bearer ${token}`
      }
    }).then((res) => {
      expect(res.status).to.eq(200)
      expect(res.body.status).to.eq("CHECKOUT")
    })
  })

  it("Deve realizar pagamento", () => {
    cy.request({
      method: "POST",
      url: `/orders/payments/${orderId}`,
      headers: {
        Authorization: `Bearer ${token}`
      }
    }).then((res) => {
      expect(res.status).to.eq(200)
      expect(res.body.status).to.eq("PAID")
    })
  })

  it("Deve cancelar pedido", () => {
    cy.request({
      method: "POST",
      url: `/orders/${orderId}/cancel`,
      headers: {
        Authorization: `Bearer ${token}`
      }
    }).then((res) => {
      expect(res.status).to.eq(200)
      expect(res.body.status).to.eq("CANCELLED")
    })
  })

  it("Deve reembolsar pedido", () => {
    cy.request({
      method: "POST",
      url: `/refunds/${orderId}`,
      headers: {
        Authorization: `Bearer ${token}`
      }
    }).then((res) => {
      expect(res.status).to.eq(200)
      expect(res.body.status).to.eq("REFUNDED")
    })
  })
})
```

---

## 🧪 Teste de Autenticação

### `cypress/e2e/auth.cy.js`

```javascript
describe("Auth API", () => {
  it("Deve realizar login com sucesso", () => {
    cy.request("POST", "/auth/login", {
      username: "admin",
      password: "123"
    }).then((res) => {
      expect(res.status).to.eq(200)
      expect(res.body).to.have.property("token")
    })
  })

  it("Deve falhar login inválido", () => {
    cy.request({
      method: "POST",
      url: "/auth/login",
      failOnStatusCode: false,
      body: {
        username: "admin",
        password: "errado"
      }
    }).then((res) => {
      expect(res.status).to.eq(401)
    })
  })
})
```

---

## 📊 Boas Práticas Aplicadas

* ✔ Uso de **Custom Commands**
* ✔ Testes independentes (com setup controlado)
* ✔ Validação de status HTTP
* ✔ Validação de regras de negócio (status do pedido)
* ✔ Simulação de fluxo real do usuário

---

## 🚀 Possíveis Evoluções

* Integração com Swagger (contract testing)
* Pipeline CI/CD (GitHub Actions)
* Testes paralelos
* Mock de banco de dados
* Validação de schema com JSON Schema / Zod

---

## 🎯 Conclusão

Os testes E2E com Cypress garantem que:

* A API funciona de ponta a ponta
* O fluxo de negócio está correto
* Regressões são detectadas rapidamente

---

## 📌 Execução dos Testes

```bash
npx cypress run
```

ou modo interativo:

```bash
npx cypress open
```
## 📌 Relatório de Execução dos Testes

<img width="1906" height="1021" alt="image" src="https://github.com/user-attachments/assets/37c85aaa-0023-45c4-9532-502c35ad231c" />


---
