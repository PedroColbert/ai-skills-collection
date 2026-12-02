# mobile-native — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/main/skills/mobile-native) (MIT, ~60k ⭐, commit `64eb3de`) · [aiforui.dev/skills/mobile-native](https://aiforui.dev/skills/mobile-native) |
| **Area / Área** | Mobile web |
| **Added / Adicionada** | 2026-11-25 |
| **Runs code? / Executa código?** | No — Markdown only (`SKILL.md`) |

---

## 🇺🇸 English

**What it does.** Makes a web app feel native on a phone: sticky hover, tap highlight flash, the 100vh bug, inputs that zoom the page, laggy taps, pull-to-refresh hijacking, safe areas and more.

**Core takeaways.**
- Every fix ships with its reason; apply where the reason applies.
- Media queries (`hover`, `pointer`, `env()`, `dvh`) over device sniffing.
- Touch and mouse are not exclusive.
- Never disable zoom — fix the input font size (16px).
- Test on real hardware.

**When to use.** Any site visited on phones (portfolios!).

**When NOT to use.** Native apps.

## 🇧🇷 Português

**O que faz.** Faz um site parecer app no celular: hover preso, flash ao tocar, bug do 100vh, inputs que dão zoom, toques lentos, notch e mais.

**Principais lições.**
- Cada correção com o motivo.
- Media queries em vez de detectar aparelho.
- Nunca desativar o zoom.
- Testar no celular de verdade.

**Quando usar.** Qualquer site acessado no celular.

**Quando NÃO usar.** Apps nativos.

---

## 🔗 Pairs with / Combina com
`better-typography` (16px inputs), `better-ui`

## 🧪 Used in / Usada em

- **2026-12-02 — MKTafility**: made a Next.js portal usable on iPhone: no tap flash or input zoom, 44px tap targets, `dvh`, tables turned into card lists, scroll-snap carousel, Home Screen icon and manifest.
- **2026-12-02 — MKTafility**: deixou um portal Next.js usável no iPhone: sem flash ao tocar nem zoom nos campos, alvos de 44px, `dvh`, tabelas viraram cartões, carrossel com scroll-snap, ícone da Tela de Início e manifest.
