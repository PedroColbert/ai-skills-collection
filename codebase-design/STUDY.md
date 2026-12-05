# codebase-design — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, ~340k ★, commit f72828b) |
| **Area / Área** | Engineering / Architecture |
| **Added / Adicionada** | 2026-12-05 |
| **Runs code? / Executa código?** | No / Não |

---

## 🇺🇸 English

**What it does.** Shared vocabulary and principles for **deep modules** (Ousterhout): a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface.

**How it works.** `SKILL.md` defines module, interface, implementation, depth, seam, adapter, leverage and locality. `DEEPENING.md` classifies dependencies (in-process, local-substitutable, remote-owned, true external) and says how to test each. `DESIGN-IT-TWICE.md` spawns 3+ sub-agents to design radically different interfaces and compares them.

**Core takeaways.**
- **Deletion test:** if deleting a module makes complexity vanish, it was a pass-through; if it reappears in N callers, it earns its keep.
- **The interface is the test surface.**
- **One adapter = hypothetical seam; two adapters = real seam.** No ports for a single implementation.
- Replace, don't layer: once tests exist at the deep interface, delete the shallow unit tests.

**When to use.** Refactoring for clarity; deciding where logic should live; reviewing whether helpers are pulling their weight.

**When NOT to use.** As an excuse for big rewrites; adding abstraction where nothing varies.

**⚠️ Caveats.** Design-it-twice is expensive (parallel sub-agents); keep it for decisions that matter.

## 🇧🇷 Português

**O que faz.** Vocabulário e princípios para **módulos profundos**: muito comportamento atrás de uma interface pequena, numa costura limpa, testável por essa interface.

**Como funciona.** Define módulo, interface, implementação, profundidade, costura, adaptador, alavanca e localidade. `DEEPENING.md` classifica as dependências e diz como testar cada tipo. `DESIGN-IT-TWICE.md` põe 3 ou mais subagentes para desenhar interfaces bem diferentes e compara.

**Principais lições.**
- **Teste da exclusão:** se apagar o módulo faz a complexidade sumir, ele só repassava; se ela reaparece em vários lugares, ele se paga.
- **A interface é a superfície de teste.**
- **Um adaptador = costura hipotética; dois = costura real.** Nada de camada para uma implementação só.
- Substituir, não empilhar: com testes na interface profunda, apague os testes rasos.

**Quando usar.** Refatorar para deixar claro; decidir onde a lógica mora; ver se funções auxiliares se pagam.

**Quando NÃO usar.** Como desculpa para reescrever tudo; criar abstração onde nada varia.

**⚠️ Cuidados.** O "design it twice" é caro (subagentes em paralelo); use em decisões importantes.

---

## 🔗 Pairs with / Combina com

`tdd`, `diagnosing-bugs`, `_studies/karpathy-guidelines`.

## 🧪 Used in / Usada em

- **2026-12-05 — mktafility**: deletion test on unused UI components (~1.9k lines removed) and one shared request-origin helper replacing four copies / teste da exclusão em componentes sem uso (~1,9 mil linhas removidas) e uma função única de endereço de origem no lugar de quatro cópias.
