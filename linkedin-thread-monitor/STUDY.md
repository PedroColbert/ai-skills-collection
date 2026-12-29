# linkedin-thread-monitor — Study / Estudo

| | |
|---|---|
| **Source / Origem** | [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) (MIT), commit `690673a` |
| **Area / Área** | Content / LinkedIn · Conteúdo / LinkedIn |
| **Added / Adicionada** | 2026-12-29 |
| **Runs code? / Executa código?** | Optional: reads LinkedIn through Apify only if `APIFY_TOKEN` exists; without it, asks you to paste the text / Opcional: lê o LinkedIn pela Apify só se existir `APIFY_TOKEN`; sem ela, pede para colar o texto |

---

## 🇺🇸 English

**What it does.** Find which of your comment threads deserve an answer now.

**How it works.** Classifies threads by time since the last reply (hot, warm, cold). Shared rules live in [`_linkedin-shared`](../_linkedin-shared/STUDY.md).

**Core takeaways.**
- After 72 h, a direct message works better than the thread.

**When to use.** Following up on comments you left.

**When NOT to use.** Writing the reply (`linkedin-reply-handler`).

**⚠️ Caveats.** Reach percentages come from vendors or the author: rules of thumb, not facts. Written for English; adapt to Portuguese.

## 🇧🇷 Português

**O que faz.** Mostra quais conversas suas merecem resposta agora.

**Como funciona.** Classifica as conversas pelo tempo desde a última resposta (quente, morna, fria). As regras comuns ficam em [`_linkedin-shared`](../_linkedin-shared/STUDY.md).

**Principais lições.**
- Depois de 72 h, mensagem direta funciona melhor que a conversa.

**Quando usar.** Acompanhar comentários que você fez.

**Quando NÃO usar.** Escrever a resposta (`linkedin-reply-handler`).

**⚠️ Cuidados.** Os percentuais de alcance vêm de fornecedores ou do autor: regra prática, não fato. Escrita para inglês; adaptar ao português.

---

## 🔗 Pairs with / Combina com
`linkedin-reply-handler`

## 🧪 Used in / Usada em

_Not used yet / Ainda não usada._
