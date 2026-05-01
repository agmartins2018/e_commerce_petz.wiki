## 📌 Objetivo

Validar a performance da API de E-commerce garantindo:

* Tempo de resposta aceitável
* Estabilidade sob carga
* Comportamento em picos de requisições

---

## 🛠️ Ferramenta Utilizada

* **K6**
* Testes baseados em JavaScript
* Execução via CLI

---

## 📦 Instalação

```bash
npm install -g k6
```

ou via Docker:

```bash
docker run -i grafana/k6 run - <script.js
```

---

## 📁 Estrutura de Testes

```
k6/
 ├── login.test.js
 ├── orders.test.js
```

---

## 🔐 Script de Login

```javascript
import http from 'k6/http'

export function login() {
  const res = http.post('http://localhost:3000/auth/login', JSON.stringify({
    username: 'admin',
    password: '123'
  }), {
    headers: { 'Content-Type': 'application/json' }
  })

  return JSON.parse(res.body).token
}
```

---

## 🧪 Teste de Carga - Orders

```javascript
import http from 'k6/http'
import { check } from 'k6'

export const options = {
  vus: 10,
  duration: '10s'
}

export default function () {
  const loginRes = http.post('http://localhost:3000/auth/login', JSON.stringify({
    username: 'admin',
    password: '123'
  }), {
    headers: { 'Content-Type': 'application/json' }
  })

  const token = JSON.parse(loginRes.body).token

  const res = http.post('http://localhost:3000/orders', JSON.stringify({
    amount: 100,
    description: 'Teste performance'
  }), {
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${token}`
    }
  })

  check(res, {
    'status 200': (r) => r.status === 200,
    'tempo < 500ms': (r) => r.timings.duration < 500
  })
}
```

---

## 📊 Métricas Avaliadas

* Tempo médio de resposta
* Percentil (p95, p99)
* Taxa de erro
* Throughput (req/s)

---

## 📈 Exemplo de Execução

```bash
k6 run k6/orders.test.js

k6 run --out web-dashboard=export=Relatorio_performance.html k6/orders.test.js

```
## 🧾 Relatorios

<img width="1892" height="884" alt="image" src="https://github.com/user-attachments/assets/119e9725-c004-4d52-a934-245100a8476e" />

Relatório Completo:
[📊 Visualizar](https://agmartins2018.github.io/e_commerce_petz/Relatorio_performance.html)

---

## 🚀 Boas Práticas

* Executar testes em ambiente isolado
* Usar dados realistas
* Monitorar CPU/memória da API
* Integrar com CI/CD

---

## 🎯 Conclusão

Os testes de performance com K6 permitem validar a robustez da API sob carga, garantindo qualidade e escalabilidade da aplicação.
