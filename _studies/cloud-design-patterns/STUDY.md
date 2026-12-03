# cloud-design-patterns — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [github/awesome-copilot](https://github.com/github/awesome-copilot) (MIT) |
| **Area / Área** | System design / reliability |
| **Added / Adicionada** | 2026-12-03 |
| **Runs code? / Executa código?** | No — guidance only |

---

## 🇺🇸 English

**What it does.** Catalog of distributed-system patterns (retry, circuit breaker, queue-based load leveling, competing consumers, leader election, health endpoint monitoring, idempotency, compensating transactions) with when to apply each.

**How it works.** SKILL.md with one section per pattern: problem, solution, trade-offs.

**Core takeaways.** Decide delivery semantics explicitly (at-most-once vs at-least-once) based on the cost of a duplicate. Back off with jitter so reconnects don't synchronize. Stop retrying when the error says retrying makes it worse (circuit breaker). Leases need a safety margin before expiry.

**When to use.** Designing or reviewing queues, workers, leases and reconnect logic, even in a single-server app.

**When NOT to use.** Simple CRUD with no background work.

**⚠️ Caveats.** Written for cloud scale; most small apps need only a few of the patterns. Pick by failure mode, not by catalog.

## 🇧🇷 Português

**O que faz.** Catálogo de padrões de sistemas distribuídos (nova tentativa, disjuntor, fila para nivelar carga, consumidores concorrentes, eleição de líder, monitoramento por rota de saúde, idempotência, transação de compensação) e quando usar cada um.

**Como funciona.** SKILL.md com uma seção por padrão: problema, solução, custos.

**Principais lições.** Escolha a garantia de entrega de propósito (no máximo uma vez ou pelo menos uma vez) pelo custo de um duplicado. Espera com variação para as reconexões não baterem juntas. Pare de tentar quando o erro diz que tentar piora (disjuntor). Reserva (lease) precisa de margem antes de vencer.

**Quando usar.** Projetar ou revisar filas, workers, reservas e reconexão, mesmo num app de um servidor só.

**Quando NÃO usar.** CRUD simples sem trabalho em segundo plano.

**⚠️ Cuidados.** Escrita para escala de nuvem; app pequeno precisa de poucos padrões. Escolha pelo tipo de falha, não pelo catálogo.

---

## 🔗 Pairs with / Combina com

`nodejs-backend-patterns` (the Node.js implementation side / o lado da implementação em Node.js).

## 🧪 Used in / Usada em

- **2026-12-03 — MKTafility**: chose at-most-once sending for WhatsApp posts (a claimed post that was cut off becomes an error, never a resend), reconnect backoff with jitter, no auto-reconnect on "replaced" sessions, lease safety margin and stale-queue expiry.
- **2026-12-03 — MKTafility**: escolheu envio "no máximo uma vez" para posts no WhatsApp (post reservado e cortado vira erro, nunca reenvio), reconexão com espera e variação, sem reconexão automática quando outra sessão assume, margem na reserva e expiração de fila parada.
