# Handoff — Câmara de Mediação Racial nas Relações de Consumo
# Documento de Entrega — Câmara de Mediação Racial nas Relações de Consumo

**Last updated / Última atualização:** 2026-09-21

This document is for whoever takes this project over next — a new developer, or the
client themselves. It's about **accounts, access, and what's still open**. For how the
code itself is organized, see [README.md](README.md).

Este documento é para quem assumir o projeto — um novo desenvolvedor ou o próprio
cliente. Ele trata de **contas, acessos e pendências**. Para a organização do código,
veja [README.md](README.md).

---

## 1. What this is / O que é isto

**EN:** A static marketing site and blog for the Câmara de Mediação Racial nas Relações
de Consumo, an initiative of Universidade Zumbi dos Palmares with technical input from
Faleck & Associados. No backend, no database — just HTML/CSS/JS files served as-is.

**PT:** Um site institucional estático e um blog para a Câmara de Mediação Racial nas
Relações de Consumo, iniciativa da Universidade Zumbi dos Palmares com aporte técnico
da Faleck & Associados. Sem backend, sem banco de dados — apenas arquivos HTML/CSS/JS
servidos como estão.

---

## 2. The moving parts / As peças em movimento

**EN:** Four separate accounts/services are involved. Whoever "owns" the project needs
access to all four — not just the code.

**PT:** Quatro contas/serviços distintos estão envolvidos. Quem for "dono" do projeto
precisa de acesso aos quatro — não apenas ao código.

| # | Service / Serviço | What it's for / Para que serve | Who has access today / Quem tem acesso hoje |
|---|---|---|---|
| 1 | **GitHub** — repo `IanSmith2005/camara-zumbi-palmares` | Source code, version history | GitHub account `IanSmith2005` |
| 2 | **Netlify** — site `cute-sawine-1943f0.netlify.app` | Hosting; auto-deploys on every push to `master` | Netlify team tied to the same person as #1 — *confirm exact login before transferring* |
| 3 | **GoDaddy** — DNS for `camarazumbi.com.br` | Domain's nameservers (`ns07`/`ns08.domaincontrol.com`) point here; this is where DNS records (CNAME/A) are added | GoDaddy account — *confirm who registered/pays for this; `.com.br` domains are registered through Registro.br even when DNS is delegated elsewhere, so there may be a second account (Registro.br) controlling the domain's actual registration* |
| 4 | **Web3Forms** | Powers the contact form (`#contato-form` → `api.web3forms.com`) via an access key hardcoded in `script.js` | Whoever created the Web3Forms account with that key — *unknown, track down before this needs rotating* |

**EN:** Fill in the blanks above with real names/emails before handing this document
onward — a checklist that just says "confirm" isn't a completed handoff.

**PT:** Preencha as lacunas acima com nomes/e-mails reais antes de repassar este
documento adiante — uma checklist que só diz "confirmar" não é uma entrega completa.

---

## 3. How a change goes live / Como uma alteração entra no ar

**EN:**
1. Edit files locally (see README.md for how).
2. Commit and push to `master` on GitHub.
3. Netlify detects the push and redeploys automatically — usually live within 1–3
   minutes. No manual deploy step, no build command, no staging environment.
4. Check `camarazumbi.com.br` (or the Netlify deploy log, in the Netlify dashboard's
   "Deploys" tab) to confirm it went live.

**PT:**
1. Edite os arquivos localmente (veja o README.md).
2. Faça commit e push para `master` no GitHub.
3. O Netlify detecta o push e republica automaticamente — geralmente no ar em 1 a 3
   minutos. Não há etapa manual de deploy, comando de build, nem ambiente de staging.
4. Confira `camarazumbi.com.br` (ou o log de deploy na aba "Deploys" do painel do
   Netlify) para confirmar que entrou no ar.

**EN:** There is no rollback button beyond Netlify's own deploy history (each previous
deploy can be "published" again from the dashboard) or `git revert`.

**PT:** Não existe botão de rollback além do próprio histórico de deploys do Netlify
(cada deploy anterior pode ser "republicado" pelo painel) ou do `git revert`.

---

## 4. The blog lives at a path, not a subdomain / O blog fica num caminho, não num subdomínio

**EN:** An earlier plan put the blog on `blog.camarazumbi.com.br` as a separate Netlify
site (managed by a different person/account). That ran into a real constraint worth
knowing about: **Netlify won't let a second, unrelated account claim any subdomain of a
domain you already have configured as a custom domain on your own site** — it's blocked
at the account level, not just the specific hostname. The fix that was actually shipped:
the blog is just a folder (`/blog`) inside this same repo, served at
`camarazumbi.com.br/blog/` by the same Netlify site. No DNS, no second account, no
Netlify team merge required.

**PT:** Um plano anterior colocaria o blog em `blog.camarazumbi.com.br` como um site
separado no Netlify (gerenciado por outra pessoa/conta). Isso esbarrou numa limitação
real, importante de conhecer: **o Netlify não permite que uma segunda conta, não
relacionada, reivindique qualquer subdomínio de um domínio que você já configurou como
domínio personalizado no seu próprio site** — o bloqueio é no nível da conta, não do
hostname específico. A solução realmente implementada: o blog é apenas uma pasta
(`/blog`) dentro deste mesmo repositório, servida em `camarazumbi.com.br/blog/` pelo
mesmo site do Netlify. Sem DNS, sem segunda conta, sem necessidade de unir times no
Netlify.

**EN:** If anyone proposes moving the blog to its own subdomain/site again, budget time
for either (a) transferring the blog's site into the same Netlify team as the main site,
or (b) accepting that only one Netlify account can ever hold `camarazumbi.com.br` or any
of its subdomains.

**PT:** Se alguém propuser mover o blog para seu próprio subdomínio/site novamente,
reserve tempo para (a) transferir o site do blog para o mesmo time do Netlify do site
principal, ou (b) aceitar que apenas uma conta do Netlify pode manter
`camarazumbi.com.br` ou qualquer um de seus subdomínios.

---

## 5. Fonts and licensing / Fontes e licenciamento

**EN:** Two custom display typefaces are used in the brand: **Hackney** (headings) and
**Berthold Akzidenz Grotesk Extended** (body, blog only). Their status:

- **Main site (`index.html`):** does **not** actually use either font — there's no
  `@font-face` rule wiring them up. It only loads Google Fonts (Barlow, Bebas Neue,
  Archivo). The loose files at `/fonts` in the project root appear to be an unused
  leftover from an earlier version.
- **Blog (`blog/styles.css`):** embeds its own copies of both fonts directly as base64
  `@font-face` data. These are **preview/personal-use files**, not commercially
  licensed. Before the blog is considered fully "live" commercially, license both:
  - **Hackney** (FS Hackney Pro Regular) — via [myfonts.com](https://www.myfonts.com),
    Web Font license, ~$80–400/year depending on monthly pageviews.
  - **Berthold Akzidenz Grotesk Extended Regular** — via
    [bertholdtypes.com](https://www.bertholdtypes.com), Web Font license, similar
    pricing tiers.
  - After purchasing, re-encode the licensed font file as base64 and replace the
    matching `@font-face src:` data-URI near the top of `blog/styles.css`.

**PT:** Duas fontes de exibição personalizadas compõem a marca: **Hackney** (títulos) e
**Berthold Akzidenz Grotesk Extended** (corpo, apenas no blog). Situação:

- **Site principal (`index.html`):** na verdade **não usa** nenhuma das duas — não há
  regra `@font-face` vinculando-as. Carrega apenas Google Fonts (Barlow, Bebas Neue,
  Archivo). Os arquivos soltos em `/fonts` na raiz do projeto parecem ser resquício não
  utilizado de uma versão anterior.
- **Blog (`blog/styles.css`):** embute cópias próprias de ambas as fontes diretamente
  como dados base64 em `@font-face`. São **arquivos de prévia/uso pessoal**, não
  licenciados comercialmente. Antes de o blog ser considerado totalmente "no ar"
  comercialmente, licencie ambas:
  - **Hackney** (FS Hackney Pro Regular) — via [myfonts.com](https://www.myfonts.com),
    licença Web Font, ~$80–400/ano conforme o volume mensal de pageviews.
  - **Berthold Akzidenz Grotesk Extended Regular** — via
    [bertholdtypes.com](https://www.bertholdtypes.com), licença Web Font, faixas de
    preço semelhantes.
  - Após a compra, recodifique o arquivo de fonte licenciado em base64 e substitua o
    `src:` correspondente em `@font-face`, no topo de `blog/styles.css`.

---

## 6. Cost table / Tabela de custos

*Approximate — verify current pricing directly with each provider before budgeting.*
*Aproximado — verifique o preço atual diretamente com cada fornecedor antes de orçar.*

| Item | Cost / Custo | Frequency / Frequência | Status |
|---|---|---|---|
| GitHub (public or private repo) | Free / Grátis | — | Active |
| Netlify (Starter plan) | Free / Grátis | — | Active — sufficient for this site's traffic |
| Domain `camarazumbi.com.br` | Varies / Varia | Annual / Anual | Active — confirm registrar/renewal owner |
| Web3Forms | Free tier likely sufficient / Provavelmente suficiente no plano grátis | — | Active — confirm submission volume against free-tier limits |
| FS Hackney Pro Regular (Web Font license) | ~$80–400 | Annual / Anual | **Pending** — blog uses unlicensed preview font |
| Berthold Akzidenz Grotesk Extended Regular (Web Font license) | ~$80–400 | Annual / Anual | **Pending** — same |

---

## 7. Pending items / Itens pendentes

**EN:**
- [ ] **Font licensing** — the blog's embedded Hackney and Berthold Akzidenz fonts are
  preview/personal-use files (see §5). License and swap before commercial launch.
- [ ] **Confirm account ownership** — fill in the real owners/logins for GitHub,
  Netlify, the domain registrar, and Web3Forms in the table in §2.
- [ ] **Verify Web3Forms submission volume** — confirm the free tier still covers
  actual contact-form traffic; the access key is hardcoded in `script.js` and would
  need updating if the account or plan changes.
- [ ] **Clean up stale files** — `archive/`, `camara-zumbi-palmares.zip`, and
  `images/carrefour-adere.png` at the project root aren't referenced by any live page
  (see README.md's "Known stale/leftover items"). Safe to delete once confirmed.
- [ ] **Replace placeholder blog content** — check `blog/index.html`'s Publicações
  section for any card still marked as example/placeholder content before treating the
  blog as finished.

**PT:**
- [ ] **Licenciamento de fontes** — as fontes Hackney e Berthold Akzidenz embutidas no
  blog são arquivos de prévia/uso pessoal (ver §5). Licencie e substitua antes do
  lançamento comercial.
- [ ] **Confirmar titularidade das contas** — preencha os donos/logins reais de GitHub,
  Netlify, registrador do domínio e Web3Forms na tabela da §2.
- [ ] **Verificar volume de envios do Web3Forms** — confirme se o plano gratuito ainda
  cobre o tráfego real do formulário de contato; a chave de acesso está fixa no
  `script.js` e precisaria ser atualizada caso a conta ou o plano mudem.
- [ ] **Limpar arquivos obsoletos** — `archive/`, `camara-zumbi-palmares.zip` e
  `images/carrefour-adere.png` na raiz do projeto não são referenciados por nenhuma
  página ativa (ver "Known stale/leftover items" no README.md). Seguro apagar após
  confirmação.
- [ ] **Substituir conteúdo de exemplo do blog** — verifique a seção Publicações do
  `blog/index.html` em busca de algum card ainda marcado como conteúdo de
  exemplo/placeholder antes de considerar o blog finalizado.

---

## 8. Making an edit without a developer / Editando sem um desenvolvedor

**EN:** If whoever inherits this isn't a developer, the lowest-friction path for small
text/image changes is:
1. Open the repo on GitHub.com in a browser (no local setup needed).
2. Click the file (e.g. `index.html`), click the pencil icon to edit.
3. Make the change, scroll down, commit directly to `master`.
4. Netlify redeploys automatically within a couple of minutes — refresh the live site
   to confirm.

This works for text edits and swapping an already-uploaded image's filename. Anything
structural (new sections, new blog posts, CSS changes) is much safer with an actual
developer and a local editor — mistakes made this way go live immediately, with no
staging environment to catch them first.

**PT:** Se quem herdar o projeto não for desenvolvedor, o caminho de menor atrito para
pequenas alterações de texto/imagem é:
1. Abra o repositório no GitHub.com pelo navegador (sem necessidade de ambiente local).
2. Clique no arquivo (ex.: `index.html`), clique no ícone de lápis para editar.
3. Faça a alteração, role para baixo e faça o commit direto em `master`.
4. O Netlify republica automaticamente em poucos minutos — atualize o site no ar para
   confirmar.

Isso funciona para edições de texto e para trocar o nome de arquivo de uma imagem já
enviada. Qualquer coisa estrutural (novas seções, novos posts do blog, alterações de
CSS) é muito mais segura com um desenvolvedor de fato e um editor local — erros feitos
por esse caminho entram no ar imediatamente, sem ambiente de staging para detectá-los
antes.

---

*Questions about this document or the codebase should go to whoever is listed as the
current developer in §2 before making structural changes.*

*Dúvidas sobre este documento ou o código devem ser direcionadas a quem estiver
listado como desenvolvedor atual na §2 antes de realizar alterações estruturais.*
