🐞 BUG 1
Incident ID: INC-001

Resumo: API permite criar pedido sem validação de campos obrigatórios
Tipo: Bug

Test Case ID: CT06
Requisito: US02 - Criar Pedido

Sistema: Plataforma Web
Versão: 1.0.0
Ambiente: QA
Data: 29/04/2026
Testador: Antonio Martins

Descrição:
A API permite criar pedidos sem amount ou description, violando regra básica de negócio.

Passos:

POST /orders
Enviar body vazio {}
Enviar com token válido

Resultado Esperado:
Retornar erro 400 informando campos obrigatórios

Resultado Obtido:
Pedido criado com valores undefined

Severidade: Alta
Prioridade: Alta
Status: Open

Evidências:

Response contém campos vazios
Não há validação no controller

-----------------------------------------------------------------------------------------------------------------

🐞 BUG 2
Incident ID: INC-002

Resumo: API retorna 400 ao invés de 404 para pedido inexistente em checkout
Tipo: Bug

Test Case ID: CT08
Requisito: US03 - Checkout

Sistema: Plataforma Web
Versão: 1.0.0
Ambiente: QA
Data: 29/04/2026
Testador: Antonio Martins

Descrição:
Ao realizar checkout de um ID inexistente, a API retorna 400 ao invés de 404.

Passos:

POST /orders/checkout/999
Enviar token válido

Resultado Esperado:
404 - Pedido não encontrado

Resultado Obtido:
400 - "Pedido não encontrado"

Severidade: Média
Prioridade: Média
Status: Open

Evidências:

Controller captura erro e retorna 400 genérico

-----------------------------------------------------------------------------------------------------------------

🐞 BUG 3
Incident ID: INC-003

Resumo: Inconsistência de mensagens de erro entre endpoints
Tipo: Bug

Test Case ID: CT08, CT12, CT15, CT18
Requisito: US03, US04, US05, US06

Sistema: Plataforma Web
Versão: 1.0.0
Ambiente: QA
Data: 29/04/2026
Testador: Antonio Martins

Descrição:
Mensagens de erro não são padronizadas (ex: “Pedido inválido”, “Pedido não encontrado”).

Passos:

Executar operações com ID inválido
Comparar respostas

Resultado Esperado:
Padrão único (ex: { message: "Pedido não encontrado" })

Resultado Obtido:
Strings diferentes e sem padrão JSON

Severidade: Média
Prioridade: Média
Status: Open

Evidências:

respostas em texto simples
ausência de padrão de erro

-----------------------------------------------------------------------------------------------------------------

🐞 BUG 4
Incident ID: INC-004

Resumo: Endpoint de cancelamento não segue padrão REST consistente
Tipo: Bug

Test Case ID: CT13
Requisito: US05 - Cancelamento

Sistema: Plataforma Web
Versão: 1.0.0
Ambiente: QA
Data: 29/04/2026
Testador: Antonio Martins

Descrição:
Endpoint /orders/{id}/cancel quebra padrão REST comparado aos demais (/payments/{id}).

Passos:

Comparar endpoints

Resultado Esperado:
Padrão consistente (ex: /orders/{id}/cancel vs /orders/{id}/payment)

Resultado Obtido:
Mistura de padrões

Severidade: Baixa
Prioridade: Média
Status: Open

Evidências:

inconsistência na API design

-----------------------------------------------------------------------------------------------------------------

🐞 BUG 5
Incident ID: INC-005

Resumo: Swagger não documenta respostas de erro (400, 401, 404)
Tipo: Bug

Test Case ID: TODOS
Requisito: Todas US

Sistema: Plataforma Web
Versão: 1.0.0
Ambiente: QA
Data: 29/04/2026
Testador: Antonio Martins

Descrição:
Swagger só documenta status 200, não cobre erros.

Passos:

Abrir /docs
Ver endpoints

Resultado Esperado:
Responses 400, 401, 404 documentados

Resultado Obtido:
Somente 200 definido

Severidade: Alta
Prioridade: Alta
Status: Open

Evidências:

contrato incompleto
quebra contract testing

-----------------------------------------------------------------------------------------------------------------

🐞 BUG 6
Incident ID: INC-006

Resumo: Falta validação de Authorization no Swagger (Authorize button inconsistente)
Tipo: Bug

Test Case ID: CT05, CT20, CT23
Requisito: US01

Sistema: Plataforma Web
Versão: 1.0.0
Ambiente: QA
Data: 29/04/2026
Testador: Antonio Martins

Descrição:
Apesar do bearerAuth definido, não há padronização global.

Passos:

Acessar Swagger
Testar endpoints

Resultado Esperado:
Autorização aplicada globalmente

Resultado Obtido:
Configuração repetida manualmente

Severidade: Baixa
Prioridade: Média
Status: Open

-----------------------------------------------------------------------------------------------------------------

🐞 BUG 7
Incident ID: INC-007

Resumo: API retorna string em erro ao invés de JSON estruturado
Tipo: Bug

Test Case ID: CT08, CT12, CT14, CT17
Requisito: Todas US

Sistema: Plataforma Web
Versão: 1.0.0
Ambiente: QA
Data: 29/04/2026
Testador: Antonio Martins

Descrição:
Erros retornam texto simples (res.send) em vez de JSON.

Passos:

Forçar erro
Ver resposta

Resultado Esperado:

{ "message": "erro" }

Resultado Obtido:
"Pedido não encontrado"

Severidade: Média
Prioridade: Alta
Status: Open

-----------------------------------------------------------------------------------------------------------------

🐞 BUG 8
Incident ID: INC-008

Resumo: Falta validação de tipo de dados (amount pode ser string)
Tipo: Bug

Test Case ID: CT06
Requisito: US02

Sistema: Plataforma Web
Versão: 1.0.0
Ambiente: QA
Data: 29/04/2026
Testador: Antonio Martins

Descrição:
API aceita qualquer tipo em amount.

Passos:

POST /orders com "amount": "abc"

Resultado Esperado:
400 erro de validação

Resultado Obtido:
Pedido criado

Severidade: Alta
Prioridade: Alta
Status: Open