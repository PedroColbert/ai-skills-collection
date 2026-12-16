# code-review — Study / Estudo

| | |
|---|---|
| **Source / Origem** | Built-in Claude Code skill (`/code-review`), not redistributed here |
| **Area / Área** | Code quality / Qualidade de código |
| **Added / Adicionada** | 2026-12-16 |
| **Runs code? / Executa código?** | No: reads the diff (or a path/branch target) and the repo |

---

## 🇺🇸 English

**What it does.** Reviews the current diff, or a named PR, branch or path, for correctness bugs, plus broken CLAUDE.md rules from medium effort up. The effort level (low → max) trades precision for recall.

**How it works.** At high effort it runs four angles inline: a line-by-line scan, an audit of removed behavior, a cross-file caller trace, and a CLAUDE.md conventions check. It dedups the results and reports up to 10 findings through a typed tool, each with a concrete failure scenario and a severity (important / pre_existing / nit). After fixes, it reports the same findings again with an outcome.

**Core takeaways.** Every finding needs a nameable failure scenario. For each removed line, ask which invariant it enforced and where that invariant lives now. Bugs in unchanged lines of a touched function are in scope.

**When to use.** Before publishing a change, or with a path target (`src worker`) to sweep code that is already merged.

**When NOT to use.** For security-boundary hunting across a whole system (use `security-audit`), or for cleanups and style (use `simplify`).

**⚠️ Caveats.** At high effort it favors recall: expect some findings that need judgment. On a clean `main` the diff is empty, so pass a target.

## 🇧🇷 Português

**O que faz.** Revisa o diff atual, ou um PR, branch ou pasta, atrás de bugs, e a partir do esforço médio também regras quebradas do CLAUDE.md. O nível de esforço (low → max) troca precisão por abrangência.

**Como funciona.** No esforço alto roda quatro ângulos na própria conversa: leitura linha a linha, auditoria do que foi removido, rastreio de quem chama entre arquivos e checagem das regras do CLAUDE.md. Junta os repetidos e relata até 10 achados por uma ferramenta tipada, cada um com cenário de falha concreto e gravidade (important / pre_existing / nit). Depois das correções, relata os mesmos achados com o resultado.

**Principais lições.** Todo achado precisa de um cenário de falha que dê para nomear. Para cada linha removida, perguntar qual regra ela garantia e onde essa regra está agora. Bug em linha não alterada de uma função mexida também conta.

**Quando usar.** Antes de publicar uma mudança, ou com uma pasta como alvo (`src worker`) para varrer código que já está na main.

**Quando NÃO usar.** Para caçar falhas de segurança no sistema inteiro (use `security-audit`) ou para limpeza e estilo (use `simplify`).

**⚠️ Cuidados.** No esforço alto ele prefere não deixar escapar nada: alguns achados pedem julgamento. Com `main` limpa o diff vem vazio, então informe um alvo.

---

## 🔗 Pairs with / Combina com

`security-audit` (system-wide security), `tdd` (regression test per fix), `simplify` (cleanups).

## 🧪 Used in / Usada em

- **2026-12-16 — mktafility** (affiliate-offer SaaS): high-effort review of `src worker scripts` alongside a full security audit. Found and fixed bugs that relied on unreliable FK cascades, a delivered post being re-queued when bookkeeping failed, string booleans in AI tools, conversions never matching their product, and races on number and team limits. Each fix has a regression test.
- **2026-12-16 — mktafility** (SaaS de ofertas de afiliados): revisão em esforço alto de `src worker scripts`, junto com a auditoria de segurança completa. Achou e corrigiu: exclusões que dependiam do cascade (que não é confiável), post entregue que voltava à fila quando a anotação falhava, sim/não em texto nas ferramentas da IA, vendas que nunca casavam com o produto e corridas nos limites de números e de equipe. Cada correção tem teste de regressão.
