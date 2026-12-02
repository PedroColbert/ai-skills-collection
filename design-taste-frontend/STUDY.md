# design-taste-frontend (tasteskill) — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT), site [tasteskill.dev](https://www.tasteskill.dev/) — version 2.5.1, commit `952435f` |
| **Area / Área** | Web design (company and landing sites) |
| **Added / Adicionada** | 2026-12-01 |
| **Runs code? / Executa código?** | Yes — Node 22+ scripts that open a headless Chrome on 127.0.0.1 to check pages, search and download licensed photos (Unsplash via picsum, Wikimedia Commons, Openverse), fetch real brand icons, and convert images with ffmpeg if installed. Adds a **Stop hook** that runs `scripts/gate.mjs`; it does nothing unless a `.taste-skill/build.json` was armed in the project. ~39 MB, mostly bundled photos, icons, scenes and 3D objects. |

---

## 🇺🇸 English

**What it does.** An "anti-slop" kit for building professional company websites at the level of figma.com and x.ai: plain copy with its own voice, one system, one section per screen, equal edges, real photographs and real product UI, a hero entrance plus one or two "dealt" moments, and a browser-based finish gate that checks it all.

**How it works.** `SKILL.md` sets nine house rules and a run: classify the business (software, gaming, tech, product, service, place) → write all copy first → plan the page as screens → *deal* (not choose) the hero, palette, type pairing and moments with scripts that keep a history so pages differ → build from `assets/starter.html` and the kit's CSS/JS → check with `copy-lint`, `consistency`, layout `check`, `shoot` and `perf` → `gate.mjs` until `GATE: PASS`. `references/` holds 22 guides (copy voice, layout, sections library, motion, cards, effects, photos, icons, perf).

**Core takeaways.**
- Decide by the kind of business: shader effects and scenes only for tech; photographs and type for everyone else.
- No captions under images, no fade-in on every section, no tilt, no carousels, no violet.
- Every interactive thing answers the pointer: cards lift 2px, photos zoom 1.02–1.03, buttons step and press.
- Write the copy before the layout; buttons are a verb plus an object; one hard fact on the first screen.
- Measure, don't eyeball: the gate checks edges, section heights, contrast, tap size at 320px and performance.

**When to use.** Marketing, company, product, shop, studio or SaaS landing pages; "this looks generic / AI-made".

**When NOT to use.** App UIs and dashboards behind a login: the one-section-per-screen rules and the gate are built for public pages. There, borrow the principles (hover layer, restraint, real content, no violet) and skip the run.

**⚠️ Caveats.** Heavy (~39 MB); needs Node 22+ and Chrome/Edge. Photo scripts reach the internet. The Stop hook runs on every stop while the skill is active (cheap when nothing is armed). Next.js projects are checked only as a static export.

## 🇧🇷 Português

**O que faz.** Um kit "anti-genérico" para sites de empresa no nível de figma.com e x.ai: texto direto com voz própria, um sistema só, uma seção por tela, margens iguais, fotos e telas reais do produto, entrada animada no topo e um ou dois "momentos", e uma checagem final no navegador.

**Como funciona.** O `SKILL.md` define nove regras e um roteiro: classificar o negócio → escrever todo o texto primeiro → planejar a página em telas → *sortear* (não escolher no gosto) o topo, a paleta, as fontes e os momentos com scripts que guardam histórico → montar a partir do `starter.html` → checar com os scripts → `gate.mjs` até `GATE: PASS`. A pasta `references/` tem 22 guias.

**Principais lições.**
- O tipo de negócio decide: efeitos de shader só para tecnologia; fotos e tipografia para o resto.
- Sem legenda embaixo de imagem, sem fade-in em toda seção, sem inclinação, sem carrossel, sem violeta.
- Tudo que é clicável responde ao mouse: cartão sobe 2px, foto aproxima 1.02–1.03, botão afunda ao clicar.
- Texto antes do layout; botão é verbo + objeto; um fato concreto na primeira tela.
- Medir em vez de achar: a checagem mede margens, alturas, contraste, área de toque a 320px e desempenho.

**Quando usar.** Landing pages e sites de empresa, loja, estúdio ou SaaS; "está com cara de template / de IA".

**Quando NÃO usar.** Telas de sistema e painéis com login: as regras de uma seção por tela e a checagem final são para páginas públicas. Nesses casos, aproveitar os princípios e pular o roteiro.

**⚠️ Cuidados.** Pesada (~39 MB); precisa de Node 22+ e Chrome/Edge. Os scripts de foto acessam a internet. O gancho de parada roda a cada fim de resposta enquanto a skill está ativa (é rápido quando nada foi armado). Projetos Next.js só são checados como exportação estática.

---

## 🔗 Pairs with / Combina com

`frontend-design` (direction), `emil-design-eng` · `apple-design` (interaction polish), `copywriting`, `better-colors`, `jury` (independent score after the gate).

## 🧪 Used in / Usada em

- **2026-12-01 — mktafility** (affiliate-deals portal, Next.js): studied tasteskill.dev as the quality bar and applied its principles (hover layer, press states, restraint, no violet, real content first) to a logged-in dashboard; the page run and gate were skipped because they target public marketing pages.
- **2026-12-01 — mktafility** (portal de ofertas de afiliados, Next.js): usou o tasteskill.dev como referência de qualidade e aplicou os princípios (resposta ao mouse, clique que afunda, contenção, nada de violeta, conteúdo real primeiro) num painel com login; o roteiro de página e a checagem final ficaram de fora porque são para páginas públicas de marketing.
- **2026-12-01 — mktafility** (redesign): used a public-domain landscape from the bundled photo library as a full-screen backdrop for a visionOS / Liquid Glass style dashboard.
- **2026-12-01 — mktafility** (redesign): usou uma paisagem em domínio público da biblioteca de fotos da skill como fundo de tela inteira para um painel no estilo visionOS / Liquid Glass.
