# ponytail — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT, ~219k ★), commit `c018488` |
| **Area / Área** | Engineering / Engenharia |
| **Added / Adicionada** | 2026-12-23 |
| **Runs code? / Executa código?** | No / Não |

---

## 🇺🇸 English

**What it does.** "Lazy senior dev" mode: the smallest change that fully solves the task, and a short reply.

**How it works.** A single `SKILL.md`. First list everything the change must reach, then take the first option that works: skip it → reuse what the codebase has → standard library or platform → installed dependency → one line → minimum code. Levels: `lite`, `full` (default), `ultra`.

**Core takeaways.**
- Lazy about the solution, never about finishing: callers, tests and fixtures the change breaks are in scope.
- Never cut validation at trust boundaries, data-loss handling, security or accessibility.
- New non-trivial logic leaves one small check behind.
- End by saying what was skipped or not checked.

**When to use.** Any coding or setup task prone to extras; reviewing a diff for bloat.

**When NOT to use.** Design exploration, where several options are the point.

**⚠️ Caveats.** Stays active for the whole session until "stop ponytail" or "normal mode". Only the main skill is here: the upstream plugin also ships hooks and six other skills (`ponytail-review`, `ponytail-audit`…), not reviewed or installed.

## 🇧🇷 Português

**O que faz.** Modo "dev sênior preguiçoso": a menor mudança que resolve a tarefa por inteiro, e uma resposta curta.

**Como funciona.** Um único `SKILL.md`. Primeiro lista tudo o que a mudança precisa alcançar, depois fica com a primeira opção que funciona: não fazer → reaproveitar o que já existe no código → biblioteca padrão ou plataforma → dependência já instalada → uma linha → o mínimo de código. Níveis: `lite`, `full` (padrão), `ultra`.

**Principais lições.**
- Preguiça na solução, nunca no acabamento: quem chama, testes e dados de teste que a mudança quebra fazem parte.
- Nunca cortar validação de entrada, proteção contra perda de dados, segurança ou acessibilidade.
- Lógica nova que não seja trivial deixa uma pequena verificação.
- Terminar dizendo o que ficou de fora ou sem conferir.

**Quando usar.** Tarefas de código ou instalação que costumam ganhar extras; revisar um diff inchado.

**Quando NÃO usar.** Exploração de design, em que ter várias opções é o objetivo.

**⚠️ Cuidados.** Fica ativa a sessão toda, até "stop ponytail" ou "normal mode". Aqui está só a skill principal: o plugin original também traz hooks e outras seis skills (`ponytail-review`, `ponytail-audit`…), não avaliadas nem instaladas.

---

## 🔗 Pairs with / Combina com

`codebase-design`, `tdd`, `_studies/karpathy-guidelines`.

## 🧪 Used in / Usada em

- **2026-12-23 — Home Assistant (Docker)**: trimmed a self-hosted setup to the settings it needs, keeping the isolation / enxugou uma instalação própria ao necessário, mantendo o isolamento.
