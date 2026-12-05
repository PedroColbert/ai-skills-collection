# deep-research — Study / Estudo

| | |
|---|---|
| **Source / Origem** | Anthropic built-in skill (`anthropic-skills:deep-research`), not redistributed here |
| **Area / Área** | Research / Pesquisa |
| **Added / Adicionada** | 2026-12-05 |
| **Runs code? / Executa código?** | No — coordinates research sub-agents that search the web and write notes |

---

## 🇺🇸 English

**What it does.** Turns a broad question into a sourced report: splits it into independent sub-topics, runs one research sub-agent per sub-topic in parallel, then a writer sub-agent merges the notes into a single report.

**How it works.** The coordinator picks a short title, creates `research_notes/<title>/` and `reports/`, briefs each researcher with key questions, sources and constraints, allows at most one extra research round, and delivers `reports/<title>.md`.

**Core takeaways.** Decompose into mutually exclusive angles (e.g. tools, official API, ban evidence, strategies). Ask researchers to label vendor claims vs facts and to say what they could not find.

**When to use.** Market or technical questions that need many sources and a recommendation (e.g. "how do competitors do X without cost?").

**When NOT to use.** Single facts, or anything a quick search answers; it is slow (several minutes) and token-heavy.

**⚠️ Caveats.** It writes folders in the working directory — in a git repo, exclude them (`.git/info/exclude`). Feed it your own measurements in the writer prompt so the report is anchored on real data.

## 🇧🇷 Português

**O que faz.** Transforma uma pergunta ampla num relatório com fontes: divide em subtemas independentes, roda um sub-agente pesquisador por subtema em paralelo e depois um redator junta as notas num relatório.

**Como funciona.** O coordenador escolhe um título curto, cria `research_notes/<título>/` e `reports/`, passa a cada pesquisador perguntas, fontes e limites, permite no máximo uma rodada extra e entrega `reports/<título>.md`.

**Principais lições.** Dividir em ângulos que não se sobrepõem (ferramentas, API oficial, relatos de banimento, estratégias). Pedir que separem afirmação de fornecedor de fato e digam o que não acharam.

**Quando usar.** Perguntas técnicas ou de mercado que pedem muitas fontes e uma recomendação (ex.: "como os concorrentes fazem X sem custo?").

**Quando NÃO usar.** Fatos isolados ou o que uma busca rápida resolve; é lenta (vários minutos) e gasta muitos tokens.

**⚠️ Cuidados.** Cria pastas no diretório de trabalho — num repositório git, exclua (`.git/info/exclude`). Passe suas próprias medições ao redator para o relatório partir de dados reais.

---

## 🔗 Pairs with / Combina com

`find-skills` (descobrir ferramentas), `dataviz` (gráficos dos achados).

## 🧪 Used in / Usada em

- **2026-12-05 — mktafility** (affiliate-offer SaaS): researched how high-volume WhatsApp offer channels post 100-250 times a day without the paid API, and how to raise channel volume safely.
- **2026-12-05 — mktafility** (SaaS de ofertas de afiliados): pesquisou como canais de ofertas do WhatsApp postam 100-250 vezes por dia sem a API paga e como aumentar o volume em canais com segurança.
