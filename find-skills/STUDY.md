# find-skills — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [vercel-labs/skills](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) (MIT, ~40k ⭐) |
| **Area / Área** | Meta / tooling |
| **Added / Adicionada** | 2026-11-14 |
| **Runs code? / Executa código?** | Yes — `npx skills find/add/update` (Node.js required) |

---

## 🇺🇸 English

**What it does.** Turns the agent into a "skill scout": when you ask *"how do I do X?"* or *"is there a skill for X?"*, it searches the open skills ecosystem through the **Skills CLI** (`npx skills`) and the [skills.sh](https://skills.sh/) leaderboard, then recommends and installs skills.

**How it works.**
1. Identifies the domain + task of the request.
2. Checks the skills.sh leaderboard for popular, battle-tested skills.
3. Runs `npx skills find <query>` if needed.
4. **Vets quality** before recommending: install count (prefer 1K+), source reputation (`anthropics`, `vercel-labs`, `microsoft`), GitHub stars.
5. Presents name, purpose, installs, install command and link.
6. Installs on request with `npx skills add <owner/repo@skill> -g -y` (`-g` = global, `-y` = no prompt).

**Key commands.**
```bash
npx skills find react performance      # search
npx skills add vercel-labs/agent-skills@react-best-practices -g -y   # install globally
npx skills update                      # update all
npx skills init my-skill               # scaffold your own
```

**When to use.** Starting a project in a new stack; repetitive tasks that probably have a skill already; looking for new skills to add to this collection.

**When NOT to use.** When an installed skill already covers the task.

**⚠️ Caveats.**
- `-y` skips confirmation — always read a skill's `SKILL.md` and scripts before installing.
- Install count ≠ safety. Low-star, unknown authors deserve a manual review.
- Because this collection lives in `~/.claude/skills` as a git repo, skills installed with `-g` land here and must be committed + documented.

## 🇧🇷 Português

**O que faz.** Transforma o agente num "olheiro de skills": quando você pergunta *"como faço X?"* ou *"tem skill para X?"*, ele busca no ecossistema aberto via **Skills CLI** (`npx skills`) e no ranking do [skills.sh](https://skills.sh/), recomenda e instala skills.

**Como funciona.**
1. Identifica domínio + tarefa do pedido.
2. Consulta o ranking do skills.sh atrás de skills populares e testadas.
3. Roda `npx skills find <busca>` se precisar.
4. **Avalia a qualidade** antes de recomendar: número de instalações (preferir 1K+), reputação da fonte, estrelas no GitHub.
5. Mostra nome, propósito, instalações, comando e link.
6. Instala quando pedido com `npx skills add <dono/repo@skill> -g -y`.

**Quando usar.** Ao começar projeto numa stack nova; tarefas repetitivas que provavelmente já têm skill; para achar skills novas para esta coleção.

**Quando NÃO usar.** Quando uma skill instalada já resolve.

**⚠️ Cuidados.**
- `-y` pula a confirmação — sempre ler o `SKILL.md` e os scripts antes de instalar.
- Muitas instalações ≠ segurança. Autores desconhecidos merecem revisão manual.
- Como esta coleção é um repositório git em `~/.claude/skills`, skills instaladas com `-g` caem aqui e precisam de commit + documentação.

---

## 🧪 Used in / Usada em

- **2026-11-23 — alessandra-colbert-portfolio**: searched "awwwards", "portfolio website", "scroll animation"; vetted candidates by installs, stars and license and picked `juliobsz/skills` (awwwards + jury).
- **2026-11-23 — alessandra-colbert-portfolio**: buscou "awwwards", "portfolio website", "scroll animation"; avaliou candidatas por instalações, estrelas e licença e escolheu `juliobsz/skills` (awwwards + jury).
- **2026-12-02 — MKTafility**: searched for mobile web/PWA and Next.js skills; picked `vercel-react-best-practices` (vercel-labs, MIT) and used the already-installed `mobile-native`.
- **2026-12-02 — MKTafility**: buscou skills de web mobile/PWA e Next.js; escolheu `vercel-react-best-practices` (vercel-labs, MIT) e usou a `mobile-native` que já estava instalada.
- **2026-12-03 — MKTafility**: searched "responsive design", "mobile first tailwind", "responsive layout"; the best match was `wshobson/agents@responsive-design` (23.6K installs, MIT, docs only), read in full; the work itself used the installed `better-layout` and `mobile-native`.
- **2026-12-03 — MKTafility**: buscou "responsive design", "mobile first tailwind", "responsive layout"; a melhor opção foi `wshobson/agents@responsive-design` (23,6 mil instalações, MIT, só documentação), lida por inteiro; o trabalho usou as já instaladas `better-layout` e `mobile-native`.
- **2026-12-03 — MKTafility**: searched backend reliability, queues and system design; picked `nodejs-backend-patterns` (wshobson/agents, MIT) and `cloud-design-patterns` (github/awesome-copilot, MIT), read without installing.
- **2026-12-03 — MKTafility**: buscou confiabilidade de backend, filas e system design; escolheu `nodejs-backend-patterns` (wshobson/agents, MIT) e `cloud-design-patterns` (github/awesome-copilot, MIT), lidas sem instalar.
- **2026-12-12 — game research (PokeIdle)**: searched "deep research", "game guide", "domain expert"; no game-specific skill met the quality bar (most under 1K installs), so the research was done directly with web-fetch subagents.
- **2026-12-12 — pesquisa de jogo (PokeIdle)**: buscou "deep research", "game guide", "domain expert"; nenhuma skill específica de jogo atingiu o padrão de qualidade (a maioria com menos de 1 mil instalações), então a pesquisa foi feita direto com subagentes web-fetch.
