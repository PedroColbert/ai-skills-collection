# karpathy-guidelines — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (originally forrestchang; ~239k ★) |
| **Area / Área** | Agent behaviour / Comportamento do agente |
| **Added / Adicionada** | 2026-12-05 |
| **Runs code? / Executa código?** | No / Não |
| **Why not copied / Por que não foi copiada** | README and plugin.json say MIT, but the repo has no LICENSE file or copyright line. Unclear → study only. / O README diz MIT, mas não há arquivo de licença nem linha de copyright. Na dúvida, só estudo. |

---

## 🇺🇸 English

**What it does.** One `CLAUDE.md` (also packaged as a skill) with four behavioural rules derived from Andrej Karpathy's post on how coding agents fail: they assume silently, over-engineer and touch code nobody asked about.

**The four rules.**
1. **Think before coding:** state assumptions, surface interpretations and trade-offs, ask when unclear.
2. **Simplicity first:** minimum code, no speculative features, abstractions or configurability.
3. **Surgical changes:** touch only what the task needs; match existing style; mention unrelated dead code, don't delete it; remove only orphans you created.
4. **Goal-driven execution:** turn tasks into verifiable goals (a failing test first), loop until verified.

**When to use.** As a standing baseline in any project's `CLAUDE.md`; when reviewing an agent's diff for scope creep.

**When NOT to use.** It biases to caution; for trivial tasks use judgment.

## 🇧🇷 Português

**O que faz.** Um `CLAUDE.md` com quatro regras de comportamento tiradas de um post do Andrej Karpathy sobre como agentes de código erram: supõem sem avisar, complicam demais e mexem no que ninguém pediu.

**As quatro regras.**
1. **Pensar antes de codar:** dizer as suposições, mostrar as interpretações e as trocas, perguntar quando não estiver claro.
2. **Simplicidade primeiro:** o mínimo de código, nada especulativo.
3. **Mudanças cirúrgicas:** mexer só no necessário, seguir o estilo existente, apontar código morto sem apagar, remover só o que a própria mudança deixou órfão.
4. **Execução guiada por meta:** transformar a tarefa em meta verificável (teste falhando antes) e repetir até confirmar.

**Quando usar.** Como base fixa no `CLAUDE.md` de qualquer projeto; ao revisar um diff de agente atrás de escopo inchado.

**Quando NÃO usar.** Ela puxa para a cautela; em tarefa trivial, bom senso.

---

## 🔗 Pairs with / Combina com

`codebase-design`, `tdd`, `diagnosing-bugs`.

## 🧪 Used in / Usada em

- **2026-12-05 — mktafility**: rules 2 and 3 guided the cleanup review (cut only what's dead or duplicated, no rewrites) / regras 2 e 3 guiaram a revisão de limpeza (cortar só o morto ou duplicado, sem reescrever).
