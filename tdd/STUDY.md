# tdd — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, ~340k ★, commit f72828b) |
| **Area / Área** | Engineering / Testing |
| **Added / Adicionada** | 2026-12-05 |
| **Runs code? / Executa código?** | No / Não |

---

## 🇺🇸 English

**What it does.** Reference for the red → green loop so tests are worth keeping.

**How it works.** `SKILL.md` (rules), `tests.md` (good vs bad tests), `mocking.md` (mock only at system boundaries). Tests live at agreed **seams** (public interfaces), one vertical slice at a time.

**Core takeaways.**
- Test behaviour through the public interface, never internals.
- No tautological tests: expected values come from an independent literal, not a recomputation.
- No horizontal slicing (all tests first): one test → one implementation → repeat.
- Mock only external systems, time and randomness; never your own modules.
- Refactoring is a review step, not part of the loop.

**When to use.** New features or bug fixes where behaviour can be pinned by a test.

**When NOT to use.** Visual tweaks; throwaway prototypes.

**⚠️ Caveats.** Says "confirm seams with the user" before writing tests; for small fixes, state the seam and proceed. Refers to Matt's `code-review` skill, which is not installed here (use the built-in `/code-review`).

## 🇧🇷 Português

**O que faz.** Referência para o ciclo vermelho → verde, para os testes valerem a pena.

**Como funciona.** Regras, exemplos de testes bons e ruins e quando usar mock (só nas bordas do sistema). Testes ficam nas **costuras** combinadas (interfaces públicas), uma fatia vertical por vez.

**Principais lições.**
- Testar comportamento pela interface pública, nunca por dentro.
- Nada de teste tautológico: o valor esperado vem de um literal independente.
- Nada de escrever todos os testes antes: um teste → uma implementação → repete.
- Mock só de sistemas externos, tempo e aleatoriedade; nunca dos próprios módulos.
- Refatorar é etapa de revisão, não do ciclo.

**Quando usar.** Funções novas ou correções em que dá para fixar o comportamento num teste.

**Quando NÃO usar.** Ajustes visuais; protótipos descartáveis.

**⚠️ Cuidados.** Pede para combinar as costuras com o usuário; em correção pequena, basta dizer qual é e seguir. Cita a skill `code-review` do autor, que não está instalada aqui (use a `/code-review` embutida).

---

## 🔗 Pairs with / Combina com

`codebase-design`, `diagnosing-bugs`.

## 🧪 Used in / Usada em

- **2026-12-05 — mktafility**: wrote the HTTPS-only download test first (red), then the helper (green); fetch mocked only at the network edge / teste do download só por HTTPS escrito antes (vermelho), depois a função (verde); mock só na borda da rede.
