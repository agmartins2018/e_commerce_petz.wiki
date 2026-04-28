<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Documentação da API – Swagger</h1><h2>📌 Visão Geral</h2><p>Esta API simula um fluxo completo de e-commerce, incluindo:</p><ul><li><p>Autenticação com JWT</p></li><li><p>Criação de pedidos</p></li><li><p>Checkout</p></li><li><p>Pagamento</p></li><li><p>Cancelamento</p></li><li><p>Reembolso</p></li></ul><p>A documentação interativa está disponível via Swagger.</p><hr><h2>🚀 Como acessar a documentação</h2><p>Após subir a aplicação:</p><pre><code>http://localhost:3000/docs
</code></pre><p>Interface gerada com <strong>Swagger UI</strong>, permitindo:</p><ul><li><p>Testar endpoints</p></li><li><p>Visualizar contratos</p></li><li><p>Validar request/response</p></li></ul><hr><h2>🔐 Autenticação</h2><p>A API utiliza <strong>JWT (Bearer Token)</strong>.</p><h3>🔑 Obter Token</h3><p><strong>Endpoint:</strong></p><pre><code>POST /auth/login
</code></pre><p><strong>Request:</strong></p><pre><code class="language-json">{
  "username": "admin",
  "password": "123"
}
</code></pre><p><strong>Response:</strong></p><pre><code class="language-json">{
  "token": "jwt_token_aqui"
}
</code></pre><hr><h3>🔒 Usar Token no Swagger</h3><ol><li><p>Clique em <strong>Authorize</strong></p></li><li><p>Insira:</p></li></ol><pre><code>Bearer SEU_TOKEN
</code></pre><hr><h2>📦 Entidade Principal</h2><h3>🧾 Order</h3><pre><code class="language-json">{
  "id": 1,
  "amount": 100,
  "description": "Compra de notebook",
  "status": "CREATED"
}
</code></pre><h3>🔄 Status possíveis:</h3><ul><li><p><code inline="">CREATED</code></p></li><li><p><code inline="">CHECKOUT</code></p></li><li><p><code inline="">PAID</code></p></li><li><p><code inline="">CANCELLED</code></p></li><li><p><code inline="">REFUNDED</code></p></li></ul><hr><h2>📚 Endpoints</h2><hr><h3>🧾 Criar Pedido</h3><pre><code>POST /orders
</code></pre><p><strong>Body:</strong></p><pre><code class="language-json">{
  "amount": 100,
  "description": "Compra de notebook"
}
</code></pre><hr><h3>📋 Listar Pedidos</h3><pre><code>GET /orders
</code></pre><hr><h3>🔍 Buscar Pedido por ID</h3><pre><code>GET /orders/{id}
</code></pre><hr><h3>🛒 Checkout</h3><pre><code>POST /orders/checkout/{id}
</code></pre><p><strong>Regra:</strong></p><ul><li><p>Só funciona se status = <code inline="">CREATED</code></p></li></ul><hr><h3>💳 Pagamento</h3><pre><code>POST /orders/payments/{id}
</code></pre><p><strong>Regra:</strong></p><ul><li><p>Só funciona se status = <code inline="">CHECKOUT</code></p></li></ul><hr><h3>❌ Cancelamento</h3><pre><code>POST /orders/{id}/cancel
</code></pre><p><strong>Regra:</strong></p><ul><li><p>Só funciona se status = <code inline="">PAID</code></p></li></ul><hr><h3>💰 Reembolso</h3><pre><code>POST /refunds/{id}
</code></pre><p><strong>Regra:</strong></p><ul><li><p>Só funciona se status = <code inline="">CANCELLED</code></p></li></ul><hr><h2>🔁 Fluxo do Pedido</h2><pre><code>CREATED → CHECKOUT → PAID → CANCELLED → REFUNDED
</code></pre><hr><h2>⚠️ Regras de Negócio</h2>
Ação | Condição obrigatória
-- | --
Checkout | Pedido deve estar CREATED
Pagamento | Pedido deve estar CHECKOUT
Cancelar | Pedido deve estar PAID
Reembolso | Pedido deve estar CANCELLED

<hr><h2>❌ Tratamento de Erros</h2><p>Exemplo:</p><pre><code class="language-json">{
  "message": "Pedido não pode ir para checkout"
}
</code></pre><p>Status HTTP comuns:</p><ul><li><p><code inline="">200</code> OK</p></li><li><p><code inline="">400</code> Regra de negócio inválida</p></li><li><p><code inline="">401</code> Não autorizado</p></li><li><p><code inline="">404</code> Não encontrado</p></li></ul><hr><h2>🧪 Testabilidade (QA)</h2><p>A API foi projetada para suportar:</p><ul><li><p>Testes automatizados com Cypress</p></li><li><p>Contract Testing com Jest + OpenAPI</p></li><li><p>Validação baseada em Swagger</p></li></ul><hr><h2>📁 Estrutura da API</h2><pre><code>src/
 ├── controllers/
 ├── routes/
 ├── services/
 ├── db/
 ├── config/
 │    └── swagger.js
</code></pre><hr><h2>📌 Observações Técnicas</h2><ul><li><p>Banco em memória (array)</p></li><li><p>JWT simples para autenticação</p></li><li><p>Swagger gerado com <code inline="">swagger-jsdoc</code></p></li><li><p>UI com <code inline="">swagger-ui-express</code></p></li></ul><hr><h2>🚀 Próximos Passos (Evolução)</h2><ul><li><p>Persistência com banco real</p></li><li><p>Testes de contrato automatizados</p></li><li><p>Pipeline CI/CD</p></li><li><p>Versionamento da API</p></li><li><p>Validação de schema (OpenAPI)</p></li></ul><hr><h2>👨‍💻 Autor</h2><p>Projeto desenvolvido para fins de estudo e prática em:</p><ul><li><p>QA Automation</p></li><li><p>Testes de API</p></li><li><p>Contract Testing</p></li><li><p>Arquitetura de testes</p></li></ul><hr></body></html><!--EndFragment-->
</body>
</html>