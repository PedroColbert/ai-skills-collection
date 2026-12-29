# linkedin-humanizer — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) (MIT), commit `690673a` |
| **Area / Área** | Content / LinkedIn · Conteúdo / LinkedIn |
| **Added / Adicionada** | 2026-12-29 |
| **Runs code? / Executa código?** | Yes, local only: `memory.py` finds your voice profile. Network only if you add keys. `test_detectors.py` uploads the draft to each detector that has a key / Sim, só local: `memory.py` acha seu perfil de voz. Rede só se você puser chaves. `test_detectors.py` envia o rascunho a cada detector que tiver chave |

---

## 🇺🇸 English

**What it does.** Audit a draft and remove AI tells without flattening the voice.

**How it works.** Three rule tiers (forensic, strict, aesthetic) plus sub-skills: audit, voice profile, rubric, judge, emoji check, detector test. Shared rules live in [`_linkedin-shared`](../_linkedin-shared/STUDY.md).

**Core takeaways.**
- Count tells per paragraph, not per word.
- Forced short sentences are a tell too.
- Detector scores disagree too much to be proof.

**When to use.** Before publishing any draft; to build your voice profile.

**When NOT to use.** Writing from scratch (`linkedin-post-writer`).

**⚠️ Caveats.** Reach percentages come from vendors or the author: rules of thumb, not facts. Written for English; adapt to Portuguese.

## 🇧🇷 Português

**O que faz.** Audita o rascunho e tira a cara de IA sem apagar a voz.

**Como funciona.** Três níveis de regra (forense, estrito, estético) e sub-skills: auditoria, perfil de voz, critérios, juiz, emojis e teste de detectores. As regras comuns ficam em [`_linkedin-shared`](../_linkedin-shared/STUDY.md).

**Principais lições.**
- Contar os sinais por parágrafo, não por palavra.
- Frase curta forçada também é sinal de IA.
- Detectores discordam demais para servir de prova.

**Quando usar.** Antes de publicar qualquer rascunho; para montar seu perfil de voz.

**Quando NÃO usar.** Escrever do zero (`linkedin-post-writer`).

**⚠️ Cuidados.** Os percentuais de alcance vêm de fornecedores ou do autor: regra prática, não fato. Escrita para inglês; adaptar ao português.

---

## 🔗 Pairs with / Combina com
`linkedin-post-writer`, `copywriting`

## 🧪 Used in / Usada em

- **2026-12-29 — LinkedIn posts**: audit of AI tells before review of a draft about MCP and authentication in FastAPI.
- **2026-12-29 — Posts do LinkedIn**: auditoria dos sinais de IA antes da revisão de um rascunho sobre MCP e autenticação no FastAPI.
