# better-layout — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [jakubkrehel/skills](https://github.com/jakubkrehel/skills/tree/main/skills/better-layout) (MIT) |
| **Area / Área** | Layout |
| **Added / Adicionada** | 2026-11-15 (portfolio project) · collection 2026-11-21 |
| **Runs code? / Executa código?** | No |

---

## 🇺🇸 English

**What it does.** Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout survives resizing, translation and RTL mirroring.

**How it works.** `SKILL.md` + `grouping-and-alignment.md` and `spacing-and-adaptivity.md`.

**Core takeaways.**
- Group with space, not lines.
- Align to shared edges; use logical properties for anything that mirrors.
- One primary action per view; hint at hidden content.
- Content bleeds, controls float; inset buttons from edges.
- Plan for growth and clipping (translations are ~30% longer).

**When to use.** Page/section layout, responsive breakpoints, i18n-ready UIs.

**When NOT to use.** Purely visual polish (use `better-ui`).

## 🇧🇷 Português

**O que faz.** Define agrupamento, alinhamento, ordem de leitura e estrutura responsiva, para o layout aguentar redimensionar, traduzir e espelhar.

**Principais lições.**
- Agrupar com espaço, não com linhas.
- Alinhar por bordas comuns.
- Uma ação principal por tela.
- Prever textos maiores (traduções).

**Quando usar.** Layout de páginas, responsividade, interfaces multilíngues.

**Quando NÃO usar.** Só acabamento visual.

---

## 🔗 Pairs with / Combina com
`better-typography`, `better-colors`

## 🧪 Used in / Usada em

- **2026-11-15 — pedro-colbert-portfolio** (online CV site, Vite + TS + GSAP + React islands): installed as a project skill for the site's design and motion work.
- **2026-11-15 — pedro-colbert-portfolio** (currículo online, Vite + TS + GSAP + ilhas React): instalada como skill do projeto para o design e as animações do site.
- **2026-11-24 — alessandra-colbert-portfolio** (static GitHub Pages site for an early childhood teacher): rebuilt the cramped contact block as one primary action plus secondary ones, grouped details with space instead of lines, used label-above-value on phones and `minmax(0,1fr)` tracks; checked at 10 widths from 320 to 1920 px with no overflow.
- **2026-11-24 — alessandra-colbert-portfolio** (site estático no GitHub Pages de uma professora de Educação Infantil): refez o bloco de contato apertado com uma ação principal e as demais secundárias, agrupou os dados por espaço em vez de linhas, usou rótulo acima do valor no celular e trilhas `minmax(0,1fr)`; conferido em 10 larguras de 320 a 1920 px, sem estouro.
- **2026-12-03 — MKTafility** (Next.js 16 + Tailwind affiliate portal): found that a long title in a single-column grid widened the page on phones and pushed the fixed header and bottom nav off-screen; fixed it everywhere with `min-width: 0` on grid items in `@layer base`, and turned truncated report rows into two-line names; checked every page at 320, 375 and 768 px.
- **2026-12-03 — MKTafility** (portal de afiliados em Next.js 16 + Tailwind): achou um título longo numa grade de uma coluna que alargava a página no celular e jogava o topo e o menu de baixo para fora da tela; corrigiu em todo o sistema com `min-width: 0` nos itens de grade em `@layer base` e trocou linhas cortadas dos relatórios por nomes em duas linhas; conferido em todas as telas em 320, 375 e 768 px.
