# security-review — Study / Estudo

| | |
|---|---|
| **Source / Origem** | Built-in Claude Code skill (`/security-review`), not redistributed here |
| **Area / Área** | Security / Segurança |
| **Added / Adicionada** | 2026-12-03 |
| **Runs code? / Executa código?** | No — reads the diff and the repo; may launch sub-agents |

---

## 🇺🇸 English

**What it does.** Security-focused review of the current branch's diff: injection, authn/authz, crypto, data exposure. Reports only high-confidence, exploitable findings.

**How it works.** Reads git status/diff/commits, runs one sub-agent to find candidates, then filters each candidate against a strict false-positive list (no DoS, no rate limiting, no theoretical races, React XSS only with unsafe APIs) and keeps confidence ≥ 8.

**Core takeaways.** Trace attacker input across privilege boundaries (anonymous → user, member → owner, account A → B). Prefer "none found, here is what was checked" over noise.

**When to use.** Before merging or publishing changes that add public routes, OAuth flows, file/URL fetching or new data access.

**When NOT to use.** As a full pentest or infra audit; for code already on the default branch the diff is empty, so give it an explicit commit range.

**⚠️ Caveats.** Empty diff on a clean `main`: pass the range (e.g. `git diff <base>..HEAD`) to the sub-agent yourself.

## 🇧🇷 Português

**O que faz.** Revisão de segurança do diff da branch: injeção, login e permissões, criptografia, vazamento de dados. Só relata falhas exploráveis com alta confiança.

**Como funciona.** Lê status, diff e commits; um sub-agente acha candidatos e cada um passa por uma lista rígida de falsos positivos (sem DoS, sem limite de taxa, sem corrida teórica, XSS em React só com API insegura). Fica só confiança ≥ 8.

**Principais lições.** Seguir o dado do atacante entre fronteiras de permissão (anônimo → usuário, membro → dono, conta A → B). Melhor "nada encontrado, e isto foi conferido" do que ruído.

**Quando usar.** Antes de juntar ou publicar mudanças com rota pública nova, OAuth, busca de arquivo/URL ou acesso novo a dados.

**Quando NÃO usar.** Como pentest completo ou auditoria de servidor; com `main` limpa o diff vem vazio, então informe um intervalo de commits.

**⚠️ Cuidados.** Diff vazio em `main` limpa: passe o intervalo (ex.: `git diff <base>..HEAD`) ao sub-agente.

---

## 🔗 Pairs with / Combina com

`code-review` (bugs), `web-design-guidelines` (UI).

## 🧪 Used in / Usada em

- **2026-12-03 — mktafility** (affiliate-offer SaaS): reviewed the last 4 commits (public art route, link-in-bio showcase, Instagram OAuth); no exploitable issue found, SSRF hardening noted as optional.
- **2026-12-03 — mktafility** (SaaS de ofertas de afiliados): revisou os 4 últimos commits (arte pública, vitrine do link da bio, OAuth do Instagram); nenhuma falha explorável, endurecimento contra SSRF anotado como opcional.
