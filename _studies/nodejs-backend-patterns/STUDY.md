# nodejs-backend-patterns — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [wshobson/agents](https://github.com/wshobson/agents) (MIT) |
| **Area / Área** | Backend (Node.js) |
| **Added / Adicionada** | 2026-12-03 |
| **Runs code? / Executa código?** | No — guidance and examples only |

---

## 🇺🇸 English

**What it does.** Reference patterns for production Node.js services: layered structure, error handling, validation, retries, graceful shutdown, health checks, logging and background jobs.

**How it works.** A single SKILL.md with short sections and code samples per pattern; no scripts.

**Core takeaways.** Handle `SIGTERM` by finishing in-flight work before exit. Retries need backoff and a cap. Expose a health endpoint that checks real dependencies. Long-running loops must not overlap themselves. Classify errors into retryable and fatal.

**When to use.** Hardening a Node worker or API before production; reviewing queue and job code.

**When NOT to use.** Frontend work, or a framework whose own docs already define these mechanics.

**⚠️ Caveats.** Generic Express-style examples; translate to the project's stack instead of copying.

## 🇧🇷 Português

**O que faz.** Padrões de referência para serviços Node.js em produção: camadas, tratamento de erro, validação, novas tentativas, desligamento gracioso, rota de saúde, logs e tarefas em segundo plano.

**Como funciona.** Um SKILL.md com seções curtas e exemplos de código por padrão; sem scripts.

**Principais lições.** No `SIGTERM`, termine o trabalho em andamento antes de sair. Nova tentativa precisa de espera crescente e limite. A rota de saúde testa dependências reais. Laço periódico não pode se sobrepor. Separe erros que valem nova tentativa dos fatais.

**Quando usar.** Endurecer um worker ou API Node antes de produção; revisar código de fila e tarefas.

**Quando NÃO usar.** Frontend, ou framework cuja documentação já define essas peças.

**⚠️ Cuidados.** Exemplos genéricos em estilo Express; adapte ao stack do projeto em vez de copiar.

---

## 🔗 Pairs with / Combina com

`cloud-design-patterns` (the "why" behind retry, circuit breaker, health monitoring / o porquê de retry, disjuntor e monitoramento).

## 🧪 Used in / Usada em

- **2026-12-03 — MKTafility**: hardened the WhatsApp worker: graceful shutdown waits for the send in progress, non-reentrant periodic jobs, retry with growing delay, `/api/health` for an uptime monitor.
- **2026-12-03 — MKTafility**: endureceu o worker do WhatsApp: desligamento espera o envio em andamento, tarefas periódicas sem sobreposição, nova tentativa com espera crescente, `/api/health` para monitor de disponibilidade.
