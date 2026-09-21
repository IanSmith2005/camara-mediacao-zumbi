# Câmara de Mediação Racial nas Relações de Consumo

**EN:** Marketing site + blog for the Câmara de Mediação Racial nas Relações de
Consumo — a joint initiative of Universidade Zumbi dos Palmares and Faleck &
Associados. Plain static HTML/CSS/JS, no build step, no framework, no backend.

**PT:** Site institucional + blog da Câmara de Mediação Racial nas Relações de
Consumo — uma iniciativa conjunta da Universidade Zumbi dos Palmares e da Faleck &
Associados. HTML/CSS/JS puro e estático, sem etapa de build, sem framework, sem
backend.

**Live site / Site no ar:** https://camarazumbi.com.br
**Blog:** https://camarazumbi.com.br/blog/

**EN:** If you're taking this project over from someone else, read
**[HANDOFF.md](HANDOFF.md)** first — it covers hosting, domain/DNS, third-party
accounts, and what's still pending. This file is the technical/developer reference.

**PT:** Se você está assumindo este projeto de outra pessoa, leia primeiro o
**[HANDOFF.md](HANDOFF.md)** — ele cobre hospedagem, domínio/DNS, contas de
terceiros e o que ainda está pendente. Este arquivo é a referência técnica/para
desenvolvedores.

---

## Stack

**EN:**
- Plain HTML5 / CSS3 / vanilla JS. No React, no bundler, no `npm install` required.
- Google Fonts (Barlow, Bebas Neue, Archivo) loaded via `<link>` on the main site.
- The blog embeds its own fonts and photos as base64 directly inside
  `blog/styles.css` and `blog/index.html` (see `blog/README.md` for why).
- Contact form submits to **Web3Forms** (a hosted form-relay API) via `fetch()` in
  `script.js` — no server code of our own.
- Hosting: **Netlify**, auto-deploying from this repo's `master` branch on every
  push.
- Domain: `camarazumbi.com.br`, DNS pointed at Netlify.

**PT:**
- HTML5 / CSS3 / JS puro. Sem React, sem bundler, sem necessidade de
  `npm install`.
- Google Fonts (Barlow, Bebas Neue, Archivo) carregadas via `<link>` no site
  principal.
- O blog embute suas próprias fontes e fotos em base64 diretamente dentro de
  `blog/styles.css` e `blog/index.html` (veja o motivo em `blog/README.md`).
- O formulário de contato envia para o **Web3Forms** (uma API hospedada de
  repasse de formulários) via `fetch()` em `script.js` — sem código de servidor
  próprio.
- Hospedagem: **Netlify**, republicando automaticamente a cada push na branch
  `master` deste repositório.
- Domínio: `camarazumbi.com.br`, com o DNS apontado para o Netlify.

## Repo layout / Estrutura do repositório

```
/
├── index.html                 Main site — all page content, one file
│                               Site principal — todo o conteúdo, um único arquivo
├── styles.css                 Main site styles (CSS custom properties at the top)
│                               Estilos do site principal (variáveis CSS no topo)
├── script.js                  Main site behavior: mobile nav, scroll effects,
│                               smooth-scroll anchors, contact form submit (Web3Forms)
│                               Comportamento do site principal: menu mobile,
│                               efeitos de scroll, âncoras suaves, envio do
│                               formulário (Web3Forms)
├── images/                    Main site images / Imagens do site principal
├── fonts/                     NOT currently used by index.html (see note below)
│                               NÃO usado atualmente pelo index.html (ver nota abaixo)
├── *.pdf                      Manuals, regulation, livretos linked from the page
│                               Manuais, regulamento, livretos linkados na página
├── archive/                   Old snapshots / source zips, not part of the live site
│                               Snapshots antigos / zips de origem, fora do site no ar
├── HANDOFF.md                 Ownership, accounts, domain/DNS, pending items
│                               Titularidade, contas, domínio/DNS, pendências
└── blog/
    ├── index.html             Blog home — "Publicações" and "Na Imprensa" sections
    │                           Página inicial do blog — seções "Publicações" e
    │                           "Na Imprensa"
    ├── styles.css             Blog styles + embedded fonts/photos (base64)
    │                           Estilos do blog + fontes/fotos embutidas (base64)
    ├── script.js              Blog behavior: mobile nav, reading-progress bar,
    │                           animations / Comportamento do blog: menu mobile,
    │                           barra de progresso de leitura, animações
    ├── README.md              How to add a new blog post or press-coverage card
    │                           Como adicionar um novo post ou card de imprensa
    └── publicacoes/           One HTML file per long-form article, plus source PDFs
                                Um arquivo HTML por artigo, mais os PDFs de origem
```

**EN — Note on `/fonts`:** the two font files at the project root
(`Berthold Akzidenz Grotesk Extended.otf`, `HackneyPersonalUseOnly.ttf`) are
**not** referenced anywhere in `index.html` or `styles.css` — there's no
`@font-face` rule pointing at them. They appear to be leftover from an earlier
version of the site. The blog uses its own copies of these same typefaces,
embedded as base64 in `blog/styles.css`, unrelated to this folder. Don't assume
the root `/fonts` folder is live anywhere before deleting or replacing it — check
first.

**PT — Nota sobre `/fonts`:** os dois arquivos de fonte na raiz do projeto
(`Berthold Akzidenz Grotesk Extended.otf`, `HackneyPersonalUseOnly.ttf`) **não**
são referenciados em nenhum lugar de `index.html` ou `styles.css` — não há
nenhuma regra `@font-face` apontando para eles. Parecem ser resquício de uma
versão anterior do site. O blog usa suas próprias cópias dessas mesmas fontes,
embutidas em base64 em `blog/styles.css`, sem relação com esta pasta. Não
presuma que a pasta `/fonts` da raiz está em uso em algum lugar antes de apagá-la
ou substituí-la — verifique antes.

## Working on it locally / Trabalhando localmente

**EN:** No install, no build. Just open the file:

- **VS Code + Live Server extension**: right-click `index.html` (or
  `blog/index.html`) → "Open with Live Server". This gives you hot-reload and
  correct relative paths.
- Or just double-click `index.html` in a file browser — most things work, but
  fetch-based features (the contact form) and some relative paths behave better
  served over `http://` than `file://`.

There's no test suite and no linter configured. Changes are verified by eye in a
browser — check both desktop and a real phone (or responsive dev tools) before
pushing, since this site has been through several mobile-specific nav bugs (see
git history).

**PT:** Sem instalação, sem build. Basta abrir o arquivo:

- **VS Code + extensão Live Server**: clique com o botão direito em
  `index.html` (ou `blog/index.html`) → "Open with Live Server". Isso dá
  hot-reload e caminhos relativos corretos.
- Ou simplesmente dê duplo clique em `index.html` no explorador de arquivos —
  a maior parte funciona, mas recursos baseados em `fetch` (o formulário de
  contato) e alguns caminhos relativos se comportam melhor servidos via `http://`
  do que via `file://`.

Não há suíte de testes nem linter configurado. As alterações são verificadas
visualmente no navegador — confira tanto no desktop quanto num celular real (ou
nas ferramentas de responsividade) antes de dar push, já que este site já passou
por vários bugs de navegação específicos de mobile (veja o histórico do git).

## How content is organized / Como o conteúdo é organizado

**EN:** Everything in `index.html` is one long file, sectioned with HTML comments
(`<!-- HERO -->`, `<!-- BENEFÍCIOS -->`, etc.) — search for the comment to jump to
a section. Section anchors (`#camara`, `#quem-somos`, `#beneficios`, `#acionar`,
`#servicos-associados`, `#contato`) are used both for the nav links and for
`data-servico` pre-selection on the contact form.

**PT:** Tudo em `index.html` é um único arquivo longo, dividido por comentários
HTML (`<!-- HERO -->`, `<!-- BENEFÍCIOS -->`, etc.) — busque pelo comentário para
pular até a seção. As âncoras de seção (`#camara`, `#quem-somos`, `#beneficios`,
`#acionar`, `#servicos-associados`, `#contato`) são usadas tanto pelos links da
navegação quanto para pré-selecionar `data-servico` no formulário de contato.

**EN:** Colors, spacing tokens etc. live as CSS custom properties at the top of
`styles.css`:

**PT:** Cores, tokens de espaçamento etc. ficam como variáveis CSS no topo de
`styles.css`:

```css
:root {
  --marrom: #1E3356;   /* primary navy / azul-marinho principal */
  --laranja: #C9A050;  /* gold accent / acento dourado */
  --offwhite: #F0EDE9;
}
```

**EN:** The blog has its own, separate palette in `blog/styles.css` (`--marinho`,
`--dourado`, `--creme`, etc.) — the two stylesheets are entirely independent;
nothing is shared between the main site and the blog except the general
navy/gold brand feel.

**PT:** O blog tem sua própria paleta separada em `blog/styles.css` (`--marinho`,
`--dourado`, `--creme`, etc.) — as duas folhas de estilo são totalmente
independentes; nada é compartilhado entre o site principal e o blog além da
identidade geral azul-marinho/dourado da marca.

**EN:** For adding blog posts or press-coverage cards, follow `blog/README.md` —
it documents the exact markup pattern (`pub-card` / `src-card` / `clip-card`) to
copy.

**PT:** Para adicionar posts ou cards de matérias de imprensa no blog, siga o
`blog/README.md` — ele documenta o padrão exato de marcação (`pub-card` /
`src-card` / `clip-card`) a ser copiado.

## Mobile navigation / Navegação mobile

**EN:** Both the main site and the blog have a hamburger-menu pattern for
screens `≤ 960px` (`.nav-toggle` button + `.nav-links` slide-down panel, wired
up in each page's `script.js`). This was added and iterated on after several
real-device bugs — if you touch nav CSS, test on an actual iPhone in Safari
before shipping, not just desktop responsive mode. Two specific gotchas already
hit and fixed once, watch for regressions:

- The main site's desktop `.nav-links` rule centers itself with
  `transform: translateX(-50%)`; the mobile override must explicitly reset
  `transform: none` or the slide-down panel only covers half the screen.
- The blog's nav used to be `position: fixed`, which has a known iOS Safari bug
  where it renders detached from the true top of the viewport. It's
  `position: sticky` now — don't change it back without testing on an iPhone.

**PT:** Tanto o site principal quanto o blog têm um menu hambúrguer para telas
`≤ 960px` (botão `.nav-toggle` + painel deslizante `.nav-links`, ligado no
`script.js` de cada página). Isso foi adicionado e ajustado depois de vários
bugs em aparelhos reais — se for mexer no CSS da navegação, teste num iPhone de
verdade no Safari antes de publicar, não só no modo responsivo do desktop. Duas
pegadinhas específicas já apareceram e foram corrigidas uma vez — cuidado com
regressões:

- A regra `.nav-links` do desktop no site principal se centraliza com
  `transform: translateX(-50%)`; o override mobile precisa resetar
  explicitamente `transform: none`, senão o painel deslizante cobre só metade
  da tela.
- A navegação do blog costumava ser `position: fixed`, que tem um bug conhecido
  no iOS Safari em que o elemento renderiza destacado do topo real da viewport.
  Agora é `position: sticky` — não volte atrás sem testar num iPhone.

## Deployment / Publicação

**EN:** Push to `master` → Netlify picks it up automatically and redeploys
(typically live within 1–3 minutes). There is no staging environment and no CI
checks — what you push is what goes live. See `HANDOFF.md` for who has access
to the Netlify project, the GitHub repo, and the domain's DNS.

**PT:** Dê push em `master` → o Netlify detecta automaticamente e republica
(geralmente no ar em 1 a 3 minutos). Não há ambiente de staging nem verificações
de CI — o que você der push é o que vai ao ar. Veja o `HANDOFF.md` para saber
quem tem acesso ao projeto no Netlify, ao repositório no GitHub e ao DNS do
domínio.

## Contact form / Formulário de contato

**EN:** `index.html`'s `#contato-form` submits via `fetch()` to Web3Forms
(`https://api.web3forms.com/submit`) using an access key hardcoded in
`script.js`. On success/failure it swaps the form's HTML for a message; on
network failure it points the user at `elisa.lucena@faleck.com.br` as a manual
fallback. See `HANDOFF.md` for who owns the Web3Forms account tied to that
access key.

**PT:** O `#contato-form` de `index.html` envia via `fetch()` para o Web3Forms
(`https://api.web3forms.com/submit`), usando uma chave de acesso fixa no
`script.js`. Em caso de sucesso/erro, o HTML do formulário é substituído por uma
mensagem; em caso de falha de rede, o usuário é direcionado a
`elisa.lucena@faleck.com.br` como alternativa manual. Veja o `HANDOFF.md` para
saber quem é dono da conta Web3Forms associada a essa chave.

## Known stale/leftover items / Itens obsoletos conhecidos

**EN:**
- `archive/` — old font source zips and a backup copy of a previous
  `index.html`. Not linked from the live site, safe to ignore or delete.
- `.vercel/` (if present locally, gitignored) — leftover from an earlier,
  abandoned attempt to host on Vercel before the project settled on Netlify. Not
  part of the repo.
- `camara-zumbi-palmares.zip`, `images/carrefour-adere.png` — working files
  dropped into the project root during handoffs of assets in chat; not
  referenced by any page. Safe to delete once confirmed unused.

**PT:**
- `archive/` — zips antigos de origem das fontes e uma cópia de backup de uma
  versão anterior do `index.html`. Não linkados no site no ar, seguro ignorar ou
  apagar.
- `.vercel/` (se existir localmente, ignorado pelo git) — resquício de uma
  tentativa anterior e abandonada de hospedar no Vercel, antes de o projeto se
  estabelecer no Netlify. Não faz parte do repositório.
- `camara-zumbi-palmares.zip`, `images/carrefour-adere.png` — arquivos de
  trabalho deixados na raiz do projeto durante a entrega de materiais pelo chat;
  não são referenciados por nenhuma página. Seguro apagar após confirmar que não
  são usados.
