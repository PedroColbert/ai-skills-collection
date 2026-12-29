# 📖 Catalog / Catálogo

Quick decision guide: which skill fits which situation.
Guia rápido de decisão: qual skill usar em cada situação.

---

## 🛠️ Meta / Tooling

### find-skills
- **EN:** Searches the open skills ecosystem (`npx skills`, skills.sh) and recommends vetted skills.
- **PT:** Busca no ecossistema aberto de skills (`npx skills`, skills.sh) e recomenda skills confiáveis.
- **Use when / Usar quando:** "is there a skill for X?", starting a project in an unfamiliar stack / começando projeto numa stack nova.
- **Avoid / Evitar:** when a skill for it is already installed here / quando já existe skill instalada aqui.
- **Pairs with / Combina com:** any — it's how new skills enter this collection / qualquer uma, é a porta de entrada da coleção.
- 📄 [STUDY.md](find-skills/STUDY.md)

---

## 🎬 Frontend / Motion

### reanimate
- **EN:** Clones an animation from a URL, video, gif or Lottie frame by frame into your codebase, then proves it matches with frame-by-frame comparisons (Playwright + ffmpeg). Handles CSS, JS, canvas, WebGL, three.js.
- **PT:** Clona uma animação de um site, vídeo, gif ou Lottie quadro a quadro para o seu código e prova que bate com comparações quadro a quadro (Playwright + ffmpeg). Funciona com CSS, JS, canvas, WebGL, three.js.
- **Use when / Usar quando:** "make it move like site X", recreate a hero/loader/carousel/hover/scroll effect, port a prototype's motion / "faz igual ao site X", recriar hero/loader/carrossel/hover/scroll.
- **Avoid / Evitar:** trivial animations; copying other brands' assets for production / animações triviais; copiar assets de outras marcas para produção.
- **Requires / Requer:** Bun, ~250 MB first setup.
- **Pairs with / Combina com:** any web frontend skill / qualquer skill de frontend web.
- 📄 [STUDY.md](reanimate/STUDY.md)

---

### animate · choreograph
- **EN:** `animate` builds **one** animation by deciding in order (should it animate → purpose → tool → properties → easing → exit → reduced motion). `choreograph` coordinates **several** elements (staggers, hero entrances, view swaps) with no uniform stagger and nothing blocking clicks.
- **PT:** `animate` cria **uma** animação decidindo na ordem certa. `choreograph` coordena **vários** elementos (stagger, entrada do hero, troca de telas).
- **Use when / Usar quando:** adding motion / adicionar animação. **Pairs with / Combina com:** `emil-design-eng`, `gsap-*`.
- 📄 [animate](animate/STUDY.md) · [choreograph](choreograph/STUDY.md)

### gsap-scrolltrigger · gsap-plugins (official GSAP)
- **EN:** Scroll-linked animation, pinning, scrub, horizontal scroll; every GSAP plugin (SplitText, ScrambleText, Flip, Draggable, MorphSVG…) — **all free**, install from public `gsap`.
- **PT:** Animação ligada à rolagem, seções presas, rolagem horizontal; todos os plugins do GSAP — **todos grátis**.
- **Use when / Usar quando:** any GSAP project (e.g. the portfolio) / qualquer projeto com GSAP.
- 📄 [gsap-scrolltrigger](gsap-scrolltrigger/STUDY.md) · [gsap-plugins](gsap-plugins/STUDY.md)

---

## 🎨 Web design & UI

### frontend-design · build-awwwards-quality-sites
- **EN:** Visual direction. `frontend-design` (Anthropic) avoids templated "AI look"; `build-awwwards-quality-sites` art-directs motion-rich portfolio/landing sites (GSAP + one smooth-scroll engine + optional Three.js, honest assets).
- **PT:** Direção visual. `frontend-design` evita a "cara de IA"; `build-awwwards-quality-sites` faz sites de portfólio/landing com direção de arte e animação.
- **Use when / Usar quando:** starting or reshaping a site / começar ou repensar um site. **Avoid / Evitar:** dashboards (awwwards).
- 📄 [frontend-design](frontend-design/STUDY.md) · [build-awwwards-quality-sites](build-awwwards-quality-sites/STUDY.md)

### awwwards · jury
- **EN:** `awwwards` builds award-caliber sites from a short brief (concept → art direction in `DESIGN.md` → GSAP + Lenis build → QA loop with a blind critic until every score ≥ 8). `jury` only scores a site, Awwwards-style, from screenshots, vitals, axe and an SEO audit, with a ranked fix list.
- **PT:** `awwwards` constrói sites nível prêmio a partir de um briefing curto (conceito → direção de arte → GSAP + Lenis → QA com crítico cego até notas ≥ 8). `jury` só avalia um site no estilo do júri do Awwwards, com lista de correções.
- **Use when / Usar quando:** portfolio or landing that must impress; "is it Awwwards-level?" / portfólio ou landing que precisa impressionar; "está no nível Awwwards?". **Avoid / Evitar:** dashboards, app UIs.
- **Requires / Requer:** Node 20+, Playwright + axe-core for QA scripts.
- 📄 [awwwards](awwwards/STUDY.md) · [jury](jury/STUDY.md)

### design-taste-frontend (tasteskill)
- **EN:** Anti-slop company and landing sites at the figma.com / x.ai bar: copy first, business kind decides effects vs. photographs, dealt (not chosen) hero/palette/type, hover layer on everything, and a headless-Chrome finish gate (`GATE: PASS`).
- **PT:** Sites de empresa e landing pages sem cara de template, no nível de figma.com / x.ai: texto primeiro, o tipo de negócio decide entre efeitos e fotos, topo/paleta/fontes sorteados, resposta ao mouse em tudo e checagem final num Chrome sem janela.
- **Use when / Usar quando:** a public site looks generic or "AI-made" / um site público está genérico. **Avoid / Evitar:** logged-in app UIs and dashboards (borrow the principles only) / painéis com login (usar só os princípios).
- **Requires / Requer:** Node 22+, Chrome or Edge; ~39 MB. Adds a Stop hook (`gate.mjs`).
- 📄 [STUDY.md](design-taste-frontend/STUDY.md)

### ui-ux-pro-max
- **EN:** Offline searchable database (styles, palettes, font pairings, UX rules, 22 stacks) + design-system generator (`MASTER.md`). Python 3.
- **PT:** Banco de dados local (estilos, paletas, fontes, regras de UX, 22 stacks) + gerador de design system. Python 3.
- **Use when / Usar quando:** no visual direction yet / ainda sem direção visual.
- 📄 [STUDY.md](ui-ux-pro-max/STUDY.md)

### emil-design-eng · better-ui · better-colors · better-typography · better-layout
- **EN:** Polish layer with exact values: interaction details (Emil), surfaces/icons/motion, colour systems & contrast, typography, layout & i18n.
- **PT:** Camada de acabamento com valores exatos: interações, superfícies, cores e contraste, tipografia, layout.
- **Use when / Usar quando:** final polish or design-system work / acabamento final ou design system.
- 📄 [emil](emil-design-eng/STUDY.md) · [ui](better-ui/STUDY.md) · [colors](better-colors/STUDY.md) · [typography](better-typography/STUDY.md) · [layout](better-layout/STUDY.md)

### web-design-guidelines
- **EN:** Audits UI code against Vercel's Web Interface Guidelines (fetched fresh each review) → `file:line` findings.
- **PT:** Audita o código da interface pelas diretrizes da Vercel (baixadas a cada revisão).
- **Use when / Usar quando:** "review my UI" before shipping / "revise minha UI" antes de publicar. **Needs internet / Precisa de internet.**
- 📄 [STUDY.md](web-design-guidelines/STUDY.md)

### vercel-react-best-practices
- **EN:** Vercel's ~70 React/Next.js performance rules ranked by impact: waterfalls, bundle size, Server Actions auth, RSC props, re-renders.
- **PT:** As ~70 regras de desempenho da Vercel para React/Next.js, por impacto: cascatas, bundle, autenticação em Server Actions, props de RSC, re-renders.
- **Use when / Usar quando:** writing or reviewing React/Next.js code, "this page is slow" / escrever ou revisar React/Next.js, "essa página está lenta". **Pairs with / Combina com:** `web-design-guidelines`, `mobile-native`.
- 📄 [STUDY.md](vercel-react-best-practices/STUDY.md)

---

## 🪄 Emil Kowalski's motion & design toolkit

Full set from [emilkowalski/skills](https://github.com/emilkowalski/skills) (with `animate`, `choreograph`, `emil-design-eng` above). Start with `/ask-emil` if unsure / comece com `/ask-emil` se tiver dúvida.

**Flow / Fluxo:** `/prototype` → build (`animate` · `choreograph` · `gestures` · `animate-expo`) → break it (`break-ui` · `/review-animations`) → `/learn-taste`.

| Situation / Situação | Skill |
|---|---|
| Don't know what it should look like / Não sei como deve ficar | `/prototype` |
| Drag, swipe, sheets / Arrastar, deslizar, sheets | `gestures` · `apple-design` |
| Expo / React Native motion | `animate-expo` |
| Animation is janky / Animação engasgando | `animation-performance` |
| What could animate? / O que dá para animar? | `find-animation-opportunities` |
| Too much motion, app feels slow / Animação demais | `remove-animations` |
| Audit all motion, plans for other agents / Auditar tudo | `improve-animations` |
| Strict motion review before merge / Revisão rigorosa | `/review-animations` |
| Don't know the effect's name / Não sei o nome do efeito | `animation-vocabulary` |
| Site feels wrong on phone / Site estranho no celular | `mobile-native` |
| Edge cases: long names, empty lists / Dados extremos | `break-ui` |
| Which library? / Qual biblioteca? | `/pick-ui-library` · `ask-sonner` |
| Save design decisions for next time / Guardar decisões | `/learn-taste` |
| Swift code | `write-swift` |

Commands in `/slash` form are **manual-only** (`disable-model-invocation`) / Os com `/barra` são **só manuais**.

---

## ✍️ Content / Conteúdo

### copywriting
- **EN:** Page copy after diagnosing the input (blank / real voice / point edit); supportable claims only; no AI tells.
- **PT:** Textos de página depois de diagnosticar o pedido; só afirmações comprováveis; sem cara de IA.
- **Use when / Usar quando:** hero copy, CV text, landing pages / textos de hero, currículo, landing pages.
- 📄 [STUDY.md](copywriting/STUDY.md)

### ugc-ad-scripts
- **EN:** Short sales-video scripts (hook, body, call to action) built only from real evidence, with disclosure rules.
- **PT:** Roteiros de vídeo curto de venda (gancho, corpo, chamada) só com provas reais e aviso de publicidade.
- **Use when / Usar quando:** product Reels, ad scripts / Reels de produto, roteiro de anúncio.
- 📄 [STUDY.md](ugc-ad-scripts/STUDY.md)

### short-form-video
- **EN:** Pacing rules for vertical video: text hook in frame one, a cut every 2–4 s, works on mute, safe areas.
- **PT:** Regras de ritmo para vídeo vertical: gancho escrito no primeiro quadro, corte a cada 2 a 4 s, funciona no mudo, áreas seguras.
- **Use when / Usar quando:** editing Reels, TikTok, Shorts / editar Reels, TikTok, Shorts.
- 📄 [STUDY.md](short-form-video/STUDY.md)

### LinkedIn Skills ([sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills), MIT)
- **EN:** Twelve skills for writing, reviewing, planning and following up on LinkedIn posts. Draft-only here: no keys configured.
- **PT:** Doze skills para escrever, revisar, planejar e acompanhar posts no LinkedIn. Aqui só geram rascunho: nenhuma chave configurada.
- **Avoid / Evitar:** LinkedIn Ads; treating their reach percentages as facts / anúncios do LinkedIn; tratar os percentuais de alcance como fato.
- 📄 [Security review and shared files / Revisão de segurança e arquivos comuns](_linkedin-shared/STUDY.md)

| Situation / Situação | Skill |
|---|---|
| New post from a topic, notes or a transcript / Post novo a partir de tema, notas ou transcrição | [`linkedin-post-writer`](linkedin-post-writer/STUDY.md) |
| Before publishing any draft; to build your voice profile / Antes de publicar qualquer rascunho; para montar seu perfil de voz | [`linkedin-humanizer`](linkedin-humanizer/STUDY.md) |
| Posts sound generic because the material is missing / O post fica genérico porque falta material | [`linkedin-interviewer`](linkedin-interviewer/STUDY.md) |
| Building an editorial calendar / Montar calendário editorial | [`linkedin-content-planner`](linkedin-content-planner/STUDY.md) |
| You already have longer content / Você já tem um conteúdo maior | [`linkedin-repurposer`](linkedin-repurposer/STUDY.md) |
| Studying a post you liked / Estudar um post de que gostou | [`linkedin-hook-extractor`](linkedin-hook-extractor/STUDY.md) |
| Commenting on a specific post / Comentar um post específico | [`linkedin-comment-drafter`](linkedin-comment-drafter/STUDY.md) |
| Your post received comments / Seu post recebeu comentários | [`linkedin-reply-handler`](linkedin-reply-handler/STUDY.md) |
| Following up on comments you left / Acompanhar comentários que você fez | [`linkedin-thread-monitor`](linkedin-thread-monitor/STUDY.md) |
| Understanding who a post reached / Entender quem o post alcançou | [`linkedin-engager-analytics`](linkedin-engager-analytics/STUDY.md) |
| Refreshing a LinkedIn profile / Atualizar o perfil do LinkedIn | [`linkedin-profile-optimizer`](linkedin-profile-optimizer/STUDY.md) |
| A company wants several people posting / A empresa quer várias pessoas publicando | [`linkedin-employee-advocacy`](linkedin-employee-advocacy/STUDY.md) |

---

## 📱 Mobile UI

### mobile-android-design
- **EN:** Material Design 3, Jetpack Compose, dynamic color, adaptive layouts (WindowSizeClass), Navigation Compose.
- **PT:** Material Design 3, Jetpack Compose, cores dinâmicas, layouts adaptativos (WindowSizeClass), Navigation Compose.
- **Use when / Usar quando:** native Android app in Kotlin/Compose / app Android nativo em Kotlin/Compose.
- **Avoid / Evitar:** Flutter, React Native or web apps (only the design principles transfer) / Flutter, React Native ou web (só os princípios de design se aplicam).
- **Pairs with / Combina com:** `mobile-ios-design` (same app on both platforms / mesmo app nas duas plataformas).
- 📄 [STUDY.md](mobile-android-design/STUDY.md)

### mobile-ios-design
- **EN:** Apple Human Interface Guidelines, SwiftUI layouts, NavigationStack/TabView, SF Symbols, Dynamic Type, materials.
- **PT:** Human Interface Guidelines da Apple, layouts SwiftUI, NavigationStack/TabView, SF Symbols, Dynamic Type, materiais.
- **Use when / Usar quando:** native iOS/iPadOS app in SwiftUI / app iOS/iPadOS nativo em SwiftUI.
- **Avoid / Evitar:** UIKit-only legacy code, cross-platform frameworks / código legado só UIKit, frameworks multiplataforma.
- **Pairs with / Combina com:** `mobile-android-design`.
- 📄 [STUDY.md](mobile-ios-design/STUDY.md)

---

## 🔧 Engineering & security / Engenharia e segurança

### security-audit ([cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), MIT)
- **EN:** Source-first security audit. A finding needs a crossed trust boundary and a concrete result; candidates are verified by independent sub-agents. Guidance mode by default; full six-phase audit only when asked.
- **PT:** Auditoria de segurança a partir do código. Falha precisa cruzar uma fronteira de confiança e ter resultado concreto; cada candidata é verificada por outro subagente. Por padrão só orienta; a auditoria completa de seis fases só quando pedida.
- **Use when / Usar quando:** before launching a SaaS, after auth / multi-tenant / webhook changes / antes de abrir um SaaS, depois de mexer em login, multi-conta ou webhooks.
- **Avoid / Evitar:** quick diff checks (use `security-review`) / conferência rápida de diff.
- 📄 [STUDY.md](security-audit/STUDY.md)

### diagnosing-bugs · tdd · codebase-design ([mattpocock/skills](https://github.com/mattpocock/skills), MIT)
- **EN:** `diagnosing-bugs`: build a fast red-capable loop before any theory. `tdd`: one test → one implementation, tests at public seams, mocks only at system edges. `codebase-design`: deep modules, deletion test, "one adapter = hypothetical seam".
- **PT:** `diagnosing-bugs`: montar um teste rápido que fica vermelho antes de qualquer teoria. `tdd`: um teste → uma implementação, testes nas interfaces públicas, mock só nas bordas. `codebase-design`: módulos profundos, teste da exclusão, "um adaptador = costura hipotética".
- **Use when / Usar quando:** hard bugs, new features with tests, cleanup refactors / bugs difíceis, funções novas com teste, refatoração de limpeza.
- **Pairs with / Combina com:** `_studies/karpathy-guidelines`, `security-audit`.
- 📄 [diagnosing-bugs](diagnosing-bugs/STUDY.md) · [tdd](tdd/STUDY.md) · [codebase-design](codebase-design/STUDY.md)

### ponytail ([DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail), MIT)
- **EN:** Lazy senior dev mode: skip it, reuse it, or write the minimum; never cuts security, validation or accessibility.
- **PT:** Modo dev sênior preguiçoso: não fazer, reaproveitar ou escrever o mínimo; nunca corta segurança, validação ou acessibilidade.
- **Use when / Usar quando:** any coding or setup task prone to extras / tarefas de código ou instalação que costumam ganhar extras.
- **Avoid / Evitar:** design exploration / exploração de design.
- **Pairs with / Combina com:** `codebase-design`, `tdd`, `_studies/karpathy-guidelines`.
- 📄 [STUDY.md](ponytail/STUDY.md)

---

## 📦 Studied collections (not installed) / Coleções estudadas (não instaladas)

### ECC — Everything Claude Code
- **EN:** Full agent-harness toolkit: 328 skills, 72 agents, 99 commands, rules, 28 hooks, memory vault, security scanner. Enforces plan → test → implement → review → verify.
- **PT:** Kit completo de "harness": 328 skills, 72 agentes, 99 comandos, regras, 28 hooks, memória e scanner de segurança. Força planejar → testar → implementar → revisar → verificar.
- **Status:** studied only. Full install blocks `npm run dev` on Windows (tmux hook) and changes every session / só estudado; a instalação completa bloqueia `npm run dev` no Windows e muda todas as sessões.
- **Cherry-pick candidates / Candidatas a trazer:** `vite-patterns`, `typescript-patterns`, `react-patterns`, `react-performance`, `make-interfaces-feel-better`, `frontend-a11y`, `seo`, `verification-loop`, `tdd-workflow`, `search-first`.
- 📄 [STUDY.md](_studies/ecc/STUDY.md)

### dataviz (built-in / embutida)
- **EN:** Claude Code built-in skill for charts and dashboards: pick the form, assign color by role, then run a validator for colorblind safety and contrast.
- **PT:** Skill embutida do Claude Code para gráficos e painéis: escolher a forma, dar cor pela função e rodar um validador de daltonismo e contraste.
- **Use when / Usar quando:** any chart, KPI tile or dashboard / qualquer gráfico, indicador ou painel.
- 📄 [STUDY.md](_studies/dataviz/STUDY.md)

### security-review (built-in / embutida)
- **EN:** Claude Code built-in security review of the branch diff; keeps only high-confidence, exploitable findings after a strict false-positive filter.
- **PT:** Revisão de segurança embutida do Claude Code sobre o diff da branch; só mantém falhas exploráveis e de alta confiança depois de um filtro rígido.
- **Use when / Usar quando:** before publishing public routes, OAuth or data-access changes / antes de publicar rotas públicas, OAuth ou acesso novo a dados.
- 📄 [STUDY.md](_studies/security-review/STUDY.md)

### code-review (built-in / embutida)
- **EN:** Claude Code built-in correctness review of the diff, a branch or a path, at a chosen effort level. Each finding carries a concrete failure scenario and a severity.
- **PT:** Revisão de bugs embutida do Claude Code sobre o diff, uma branch ou uma pasta, no nível de esforço escolhido. Cada achado vem com cenário de falha e gravidade.
- **Use when / Usar quando:** before publishing, or to sweep merged code by path / antes de publicar, ou para varrer código já na main por pasta.
- 📄 [STUDY.md](_studies/code-review/STUDY.md)

### deep-research (built-in / embutida)
- **EN:** Anthropic built-in skill that splits a question into sub-topics, runs parallel research sub-agents and merges their notes into one sourced report.
- **PT:** Skill embutida da Anthropic que divide a pergunta em subtemas, roda pesquisadores em paralelo e junta as notas num relatório com fontes.
- **Use when / Usar quando:** multi-source technical or market research with a recommendation / pesquisa técnica ou de mercado com muitas fontes e recomendação.
- 📄 [STUDY.md](_studies/deep-research/STUDY.md)

### nodejs-backend-patterns ([wshobson/agents](https://github.com/wshobson/agents), MIT)
- **EN:** Production Node.js patterns: graceful shutdown, retries with backoff, health checks, non-overlapping jobs.
- **PT:** Padrões de Node.js em produção: desligamento gracioso, novas tentativas com espera, rota de saúde, tarefas sem sobreposição.
- **Use when / Usar quando:** hardening a worker or API / endurecer um worker ou API.
- 📄 [STUDY.md](_studies/nodejs-backend-patterns/STUDY.md)

### cloud-design-patterns ([github/awesome-copilot](https://github.com/github/awesome-copilot), MIT)
- **EN:** Reliability patterns catalog: retry, circuit breaker, leases, idempotency, delivery semantics, health monitoring.
- **PT:** Catálogo de padrões de confiabilidade: nova tentativa, disjuntor, reservas, idempotência, garantia de entrega, monitoramento.
- **Use when / Usar quando:** designing queues, workers and reconnect logic / projetar filas, workers e reconexão.
- 📄 [STUDY.md](_studies/cloud-design-patterns/STUDY.md)

### karpathy-guidelines ([multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), no license file)
- **EN:** Four rules for coding agents: think before coding, simplicity first, surgical changes, goal-driven execution.
- **PT:** Quatro regras para agentes: pensar antes de codar, simplicidade primeiro, mudanças cirúrgicas, execução guiada por meta.
- **Use when / Usar quando:** as a baseline in any `CLAUDE.md`; reviewing diffs for scope creep / como base em qualquer `CLAUDE.md`; revisar diffs com escopo inchado.
- 📄 [STUDY.md](_studies/karpathy-guidelines/STUDY.md)

---

## 🔭 Wishlist / Para estudar

Related skills from the same sources worth evaluating / Skills relacionadas das mesmas fontes que vale avaliar:
- `wshobson/agents` → `react-native-design`, `responsive-design`, `accessibility-compliance`, `design-system-patterns`
