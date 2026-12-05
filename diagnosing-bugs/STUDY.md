# diagnosing-bugs — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, ~340k ★, commit f72828b) |
| **Area / Área** | Engineering / Debugging |
| **Added / Adicionada** | 2026-12-05 |
| **Runs code? / Executa código?** | Ships a bash template (`scripts/hitl-loop.template.sh`) that only prompts a human and prints answers. / Traz um modelo bash que só faz perguntas a uma pessoa e imprime as respostas. |

---

## 🇺🇸 English

**What it does.** A six-phase discipline for hard bugs: build a feedback loop → reproduce and minimise → 3–5 ranked falsifiable hypotheses → instrument one variable at a time → regression test + fix → cleanup.

**How it works.** Phase 1 is the whole skill: one fast, deterministic, agent-runnable command that goes red on *this* bug (failing test, curl, CLI fixture, headless browser, replayed trace, bisect harness…). No red-capable command, no hypotheses. Debug logs carry a unique tag (`[DEBUG-a4f2]`) so cleanup is one grep. Secrets are redacted in everything shown.

**Core takeaways.** The feedback loop is the fix. Minimise until every element is load-bearing. Write hypotheses as predictions. If no correct test seam exists, that is an architecture finding.

**When to use.** "It's broken / flaky / slow" with no obvious cause; regressions.

**When NOT to use.** Typos and one-line obvious fixes.

**⚠️ Caveats.** Mentions `GLOSSARY.md` and ADRs from Matt's setup; they are optional here.

## 🇧🇷 Português

**O que faz.** Disciplina em seis fases para bugs difíceis: montar um ciclo de verificação → reproduzir e reduzir → 3 a 5 hipóteses testáveis em ordem → medir uma variável por vez → teste de regressão + correção → limpeza.

**Como funciona.** A fase 1 é a skill inteira: um comando rápido, determinístico, que o agente roda sozinho e que fica vermelho *neste* bug. Sem esse comando, nada de hipótese. Logs de depuração levam uma marca única para sumirem com um grep. Segredos são ocultados em tudo o que é mostrado.

**Principais lições.** O ciclo de verificação é a correção. Reduzir até cada elemento ser necessário. Hipótese é previsão. Se não há lugar certo para o teste, isso é um problema de arquitetura.

**Quando usar.** "Quebrou / falha às vezes / ficou lento" sem causa óbvia; regressões.

**Quando NÃO usar.** Erros de digitação e correções óbvias de uma linha.

**⚠️ Cuidados.** Cita `GLOSSARY.md` e ADRs do setup do autor; aqui são opcionais.

---

## 🔗 Pairs with / Combina com

`tdd`, `codebase-design`, `security-audit`.

## 🧪 Used in / Usada em
