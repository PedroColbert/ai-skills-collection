# vercel-react-best-practices — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (MIT) |
| **Area / Área** | React / Next.js performance |
| **Added / Adicionada** | 2026-12-02 |
| **Runs code? / Executa código?** | No — guidelines only / Não, só diretrizes |

---

## 🇺🇸 English

**What it does.** Vercel Engineering's performance rulebook for React and Next.js, written for agents: ~70 rules in 8 categories, each ranked by impact (critical → incremental).

**How it works.** `SKILL.md` lists the categories and when to apply them. `AGENTS.md` is the full compiled guide. `rules/` has one file per rule with a wrong vs. right example and the impact. Read only the rules that match the code you are touching.

**Core takeaways.**
- Kill waterfalls first: start independent awaits together (`Promise.all`), and don't await before you branch.
- Bundle size: no barrel imports, dynamic-import heavy client code, defer third-party scripts.
- Server: authenticate inside every Server Action (they are public endpoints), dedupe with `React.cache`, keep RSC props small.
- Client: derive state during render instead of syncing it in effects, use transitions for non-urgent updates, keep effect dependencies narrow.

**When to use.** Writing or reviewing React/Next.js code, data fetching, Server Actions, bundle work, "this page is slow".

**When NOT to use.** Non-React stacks; pure visual polish (use the design skills); micro-optimizing code that isn't hot.

**⚠️ Caveats.** Written for current Next.js; check your version's docs (APIs move fast, e.g. Next 16 `cacheComponents`). Rules are advice, not a linter: measure before rewriting.

## 🇧🇷 Português

**O que faz.** O manual de desempenho da Vercel para React e Next.js, escrito para agentes: ~70 regras em 8 categorias, cada uma classificada por impacto (crítico → incremental).

**Como funciona.** O `SKILL.md` lista as categorias e quando aplicar. O `AGENTS.md` é o guia completo. A pasta `rules/` tem um arquivo por regra, com exemplo errado x certo e o impacto. Leia só as regras ligadas ao código que está mexendo.

**Principais lições.**
- Primeiro acabe com cascatas: dispare awaits independentes juntos (`Promise.all`) e não espere antes de decidir o caminho.
- Tamanho do bundle: nada de import de barril, import dinâmico para código pesado no cliente, scripts de terceiros depois.
- Servidor: autentique dentro de toda Server Action (são endpoints públicos), deduplique com `React.cache`, mande props pequenas para o cliente.
- Cliente: derive estado no render em vez de sincronizar em efeitos, use transições para atualizações não urgentes, dependências de efeito enxutas.

**Quando usar.** Escrever ou revisar código React/Next.js, busca de dados, Server Actions, bundle, "essa página está lenta".

**Quando NÃO usar.** Stacks sem React; acabamento visual (use as skills de design); otimizar código que não é gargalo.

**⚠️ Cuidados.** Feita para o Next.js atual; confira a documentação da sua versão (as APIs mudam rápido, ex.: `cacheComponents` no Next 16). São conselhos, não um linter: meça antes de reescrever.

---

## 🔗 Pairs with / Combina com

`web-design-guidelines` (same upstream / mesma origem) · `mobile-native` · `emil-design-eng`

## 🧪 Used in / Usada em

- **2026-12-02 — MKTafility**: review of a Next.js 16 portal; confirmed every Server Action checks the user and dashboard queries run in parallel.
- **2026-12-02 — MKTafility**: revisão de um portal Next.js 16; confirmou que toda Server Action checa o usuário e que as consultas do painel rodam em paralelo.
