# security-audit — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT, ~82k ★, commit c1c8a8c) |
| **Area / Área** | Security / Segurança |
| **Added / Adicionada** | 2026-12-05 |
| **Runs code? / Executa código?** | Only two local Node validators (`validate-findings.cjs`, `validate-coverage-ledger.cjs`) that check the JSON output. No network, no shell. / Só dois validadores Node locais que conferem o JSON de saída. Sem rede, sem shell. |

---

## 🇺🇸 English

**What it does.** A defensive, source-first security audit. A finding only counts when it names who crosses which trust boundary, what control it defeats and the concrete result. Everything else is rejected or parked as `needs_validation` (no severity).

**How it works.** Two modes. *Guidance mode* (default) uses only the relevant reference files for a question or focused review and writes nothing. *Full audit mode* (only when explicitly asked) runs six phases: reconnaissance → coverage-led hunting waves with isolated sub-agents → independent validation of each candidate → `findings.json` checked against `report-schema.json` → independent re-verification → `REPORT.md`. Output goes to `~/security-audit-skill/<repo>/run-N`, outside the repo. Domain companions: web/auth, data isolation, cloud/deploy, supply chain, client-side, AI/LLM, resource exhaustion, protocols, memory safety, desktop/mobile IPC.

**Core takeaways.**
- No boundary + no result = not a finding. Missing best practice is not a vulnerability.
- Priority is not certainty: only confirmed records get severity, capped by demonstrated impact.
- Never probe live systems; target code runs only in a sandbox with no network, or not at all.
- Coverage ledger: say what was covered, never imply "the rest is fine".
- Fix = the smallest source change at the last trusted decision point, plus a regression test.

**When to use.** Before launching a SaaS or public routes; after auth, multi-tenant or webhook changes; for "was this exploitable?" questions.

**When NOT to use.** Quick diff checks (use built-in `security-review`); generic hardening checklists.

**⚠️ Caveats.** Full mode is expensive (many sub-agents). On Windows there is no OS sandbox, so the skill correctly refuses to execute target code and relies on static analysis plus existing tests.

## 🇧🇷 Português

**O que faz.** Auditoria de segurança defensiva, a partir do código. Uma falha só conta se disser quem atravessa qual fronteira de confiança, que controle derruba e o resultado concreto. O resto é descartado ou fica como `needs_validation` (sem gravidade).

**Como funciona.** Dois modos. *Orientação* (padrão): usa só os arquivos de referência que importam para a pergunta e não grava nada. *Auditoria completa* (só quando pedida): seis fases — reconhecimento → caça em ondas com subagentes isolados → validação independente de cada candidata → `findings.json` conferido pelo schema → nova verificação independente → `REPORT.md`. A saída fica fora do repositório.

**Principais lições.**
- Sem fronteira e sem resultado, não é falha. Falta de boa prática não é vulnerabilidade.
- Prioridade não é certeza: só falha confirmada recebe gravidade, limitada ao impacto demonstrado.
- Nunca testar sistema no ar; código do alvo só roda em sandbox sem rede, ou não roda.
- Registro de cobertura: dizer o que foi coberto, nunca dar a entender que "o resto está ok".
- Correção = a menor mudança no último ponto confiável, com teste de regressão.

**Quando usar.** Antes de abrir um SaaS ou rotas públicas; depois de mexer em login, multi-conta ou webhooks.

**Quando NÃO usar.** Conferência rápida de um diff (use a `security-review` embutida); listas genéricas de endurecimento.

**⚠️ Cuidados.** O modo completo custa caro (muitos subagentes). No Windows não há sandbox do sistema, então ela se recusa a executar o código do alvo e fica na análise estática e nos testes existentes.

---

## 🔗 Pairs with / Combina com

`security-review` (built-in, diff-level), `tdd` (regression test for each fix), `diagnosing-bugs`.

## 🧪 Used in / Usada em

- **2026-12-23 — Home Assistant**: guidance-mode review of a remote-access design before opening anything; replaced an exposed login page with identity check at the edge, one allowed path and a non-admin user / revisão em modo orientação de um desenho de acesso remoto antes de abrir qualquer coisa; trocou uma tela de login exposta por conferência de identidade na borda, um único caminho liberado e um usuário sem administrador.
- **2026-12-16 — mktafility**: full-mode audit (8 source-only hunters by area, coverage ledger). Found an SSRF through Baileys group images, an open redirect in the MCP OAuth authorize route, uncapped WhatsApp test sends (ban risk), and root-run deploy-script trust issues, plus about 20 medium and hardening items. All were fixed with regression tests. The run is marked incomplete because no Windows sandbox was available for independent verification / auditoria completa (8 investigadores por área, só leitura de código). Achou SSRF pela foto do grupo no Baileys, redirecionador aberto no OAuth do conector de IA, "Enviar teste" sem limite e falhas de confiança no script de publicação que roda como root, além de uns 20 itens médios e de endurecimento. Tudo corrigido com testes de regressão.
- **2026-12-05 — mktafility**: guidance-mode audit of the multi-tenant portal (auth, sessions, account isolation, public routes, worker). One fix: server-side downloads of account-supplied URLs now HTTPS-only on every redirect / auditoria em modo orientação do portal multi-conta. Uma correção: downloads de endereços vindos das contas agora só por HTTPS em cada redirecionamento.
