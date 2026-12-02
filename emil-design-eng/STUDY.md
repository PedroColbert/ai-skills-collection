# emil-design-eng — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) (MIT) |
| **Area / Área** | UI polish / Design engineering |
| **Added / Adicionada** | 2026-11-15 (portfolio project) · collection 2026-11-21 |
| **Runs code? / Executa código?** | No |

---

## 🇺🇸 English

**What it does.** Emil Kowalski's design-engineering philosophy: the invisible details that make software feel great (press/hover states, popover origin, tooltip timing, transitions vs keyframes, clip-path, drag details).

**How it works.** A single long `SKILL.md`: philosophy, a required review format, the animation decision framework, springs, and component-building principles.

**Core takeaways.**
- Taste is trained; unseen details compound.
- Buttons respond instantly (press scale ~0.96).
- Never animate from `scale(0)`; popovers grow from their trigger.
- Skip tooltip delay on subsequent hovers.
- CSS transitions over keyframes for interruptible UI; springs for pointer-driven motion.

**When to use.** Reviewing or building a component's interactions and polish when no narrower skill fits.

**When NOT to use.** Full page art direction (use `frontend-design` / `build-awwwards-quality-sites`).

## 🇧🇷 Português

**O que faz.** A filosofia de design engineering do Emil Kowalski: os detalhes invisíveis que fazem um software parecer ótimo.

**Principais lições.**
- Gosto se treina; detalhes somam.
- Botões respondem na hora.
- Nunca animar a partir de `scale(0)`.
- Transições CSS em vez de keyframes para UI interrompível.

**Quando usar.** Revisar ou construir as interações de um componente.

**Quando NÃO usar.** Direção de arte da página inteira.

---

## 🔗 Pairs with / Combina com
`animate`, `better-ui`

## 🧪 Used in / Usada em

- **2026-11-15 — pedro-colbert-portfolio** (online CV site, Vite + TS + GSAP + React islands): installed as a project skill for the site's design and motion work.
- **2026-11-15 — pedro-colbert-portfolio** (currículo online, Vite + TS + GSAP + ilhas React): instalada como skill do projeto para o design e as animações do site.
- **2026-12-01 — mktafility** (personal affiliate-marketing dashboard, Next.js 16): polish review of the portal; found missing press feedback, silent server actions (no pending/optimistic state), native confirm() dialogs, loading-skeleton flash and an over-broad reduced-motion rule.
- **2026-12-01 — mktafility** (painel pessoal de marketing de afiliados, Next.js 16): revisão de acabamento do portal; apontou falta de resposta ao clique, ações sem estado de espera, confirm() nativo, skeleton piscando e regra de movimento reduzido ampla demais.
