# dataviz — Study / Estudo

| | |
|---|---|
| **Source / Origem** | Built-in Claude Code skill (bundled, not redistributed here) |
| **Area / Área** | Data visualization / Visualização de dados |
| **Added / Adicionada** | 2026-12-01 |
| **Runs code? / Executa código?** | Yes — `scripts/validate_palette.js` (Node), a palette validator run locally |

---

## 🇺🇸 English

**What it does.** A procedure for building charts, stat tiles and dashboards that read correctly: pick the form first, assign color by its job, then *compute* (not eyeball) whether the palette is colorblind-safe.

**How it works.** Seven ordered steps (form → color role → validate → mark specs → hover layer → accessibility → look at it), reference files for each step, and a validator that checks lightness band, chroma, CVD separation, normal-vision floor and contrast against a given surface (`--mode dark --surface "#hex"`).

**Core takeaways.** Color comes last. One hero number per view, in the body sans (not a display face). Never dual axes. Text uses text colors, never the series color. Status colors are reserved. Dark mode is chosen and validated, not auto-flipped.

**When to use.** Any chart, sparkline, KPI tile or dashboard, in any library or plain SVG.

**When NOT to use.** Pure tables with no visual encoding.

**⚠️ Caveats.** Brand colors often fail (yellows fall outside the lightness band on dark surfaces); be ready to swap a brand hue for a validated one and keep identity via labels.

## 🇧🇷 Português

**O que faz.** Um roteiro para gráficos, indicadores e painéis que se leem certo: escolher a forma primeiro, dar cor pela função e *calcular* (não chutar) se a paleta funciona para daltônicos.

**Como funciona.** Sete passos em ordem (forma → papel da cor → validar → especificação das marcas → dica ao passar o mouse → acessibilidade → olhar o resultado), referências para cada passo e um validador que mede faixa de luminosidade, saturação, separação para daltonismo, piso de visão normal e contraste contra o fundo (`--mode dark --surface "#hex"`).

**Principais lições.** A cor vem por último. Um único número em destaque por tela, na fonte do texto (não na de títulos). Nunca dois eixos verticais. Texto usa cor de texto, não a cor da série. Cores de status são reservadas. Modo escuro é escolhido e validado, não invertido automaticamente.

**Quando usar.** Qualquer gráfico, minigráfico, indicador ou painel, em qualquer biblioteca ou SVG puro.

**Quando NÃO usar.** Tabelas simples sem codificação visual.

**⚠️ Cuidados.** Cores de marca costumam falhar (amarelos ficam fora da faixa de luminosidade em fundo escuro); troque por uma cor validada e mantenha a identidade pelo rótulo.

---

## 🔗 Pairs with / Combina com

`frontend-design` (visual direction), `better-colors` (color systems).

## 🧪 Used in / Usada em

- **2026-12-01 — mktafility** (affiliate-marketing dashboard, dark "vault" theme): area chart with crosshair tooltip, KPI sparklines and a store split bar; the validator rejected Mercado Livre yellow on the dark surface, so the store pair became orange/blue.
- **2026-12-01 — mktafility** (painel de marketing de afiliados, tema escuro "cofre"): gráfico de área com dica ao passar o mouse, minigráficos nos indicadores e barra de divisão por loja; o validador reprovou o amarelo do Mercado Livre no fundo escuro, então o par de lojas virou laranja/azul.
