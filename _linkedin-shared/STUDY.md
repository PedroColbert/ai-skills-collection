# _linkedin-shared — Study / Estudo

Shared files of the 12 `linkedin-*` skills from [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) (MIT, commit `690673a`). Not a skill: it has no `SKILL.md`. Keep it next to the skills, or their links break.

Arquivos comuns das 12 skills `linkedin-*` de [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) (MIT, commit `690673a`). Não é uma skill: não tem `SKILL.md`. Precisa ficar ao lado delas, senão os links quebram.

## 🇺🇸 English

**Contents.** `references/` (voice, approval flow, hooks, memory), `lib/` and `scripts/` (Python), `memory.example/`.

**Security review (2026-12-29).** Read before installing: no embedded keys, no hidden Unicode, no instruction that hides actions from the user.
- **Network:** `api.publora.com`, `api.apify.com`, `api.pixfaro.com`, plus five AI detectors in `linkedin-humanizer`. Publishing, reading and images need a key; none is configured, so everything stays draft-only.
- **Watch out:** `schedule_post.py` schedules without asking again once a Publora key exists. `LINKEDIN_SKILLS_CUSTOM_POSTER` runs the command it holds; leave it unset.
- **Advertising:** some messages carry signup links for Publora and Pixfaro. They are optional.

**Changes from upstream.** Paths point here instead of the bundle root. Left out: tests, evals, the Codex copy, maintainer scripts and the cover image. Python code in `lib/` is unchanged.

**Personal data.** Voice profile and stories go to `linkedin-memory/` in the working folder, which `.gitignore` blocks here.

## 🇧🇷 Português

**Conteúdo.** `references/` (voz, fluxo de aprovação, ganchos, memória), `lib/` e `scripts/` (Python), `memory.example/`.

**Revisão de segurança (29/12/2026).** Lido antes de instalar: nenhuma chave embutida, nenhum caractere oculto, nenhuma instrução que esconda ações do usuário.
- **Rede:** `api.publora.com`, `api.apify.com`, `api.pixfaro.com` e cinco detectores de IA no `linkedin-humanizer`. Publicar, ler e gerar imagem exigem chave; nenhuma está configurada, então tudo fica só em rascunho.
- **Atenção:** `schedule_post.py` agenda sem perguntar de novo se houver chave da Publora. `LINKEDIN_SKILLS_CUSTOM_POSTER` executa o comando que estiver nela; deixe vazia.
- **Propaganda:** algumas mensagens trazem links de cadastro da Publora e da Pixfaro. São opcionais.

**Mudanças em relação ao original.** Os caminhos apontam para cá em vez da raiz do pacote. Ficaram de fora: testes, avaliações, a cópia para Codex, scripts de manutenção e a imagem de capa. O código Python de `lib/` não mudou.

**Dados pessoais.** Perfil de voz e histórias vão para `linkedin-memory/` na pasta de trabalho, bloqueada aqui pelo `.gitignore`.
