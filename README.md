# Câmara de Mediação Racial nas Relações de Consumo

Marketing site + blog for the Câmara de Mediação Racial nas Relações de Consumo — a joint
initiative of Universidade Zumbi dos Palmares and Faleck & Associados. Plain static
HTML/CSS/JS, no build step, no framework, no backend.

**Live site:** https://camarazumbi.com.br
**Blog:** https://camarazumbi.com.br/blog/

If you're taking this project over from someone else, read **[HANDOFF.md](HANDOFF.md)**
first — it covers hosting, domain/DNS, third-party accounts, and what's still pending.
This file is the technical/developer reference.

---

## Stack

- Plain HTML5 / CSS3 / vanilla JS. No React, no bundler, no `npm install` required.
- Google Fonts (Barlow, Bebas Neue, Archivo) loaded via `<link>` on the main site.
- The blog embeds its own fonts and photos as base64 directly inside `blog/styles.css`
  and `blog/index.html` (see `blog/README.md` for why).
- Contact form submits to **Web3Forms** (a hosted form-relay API) via `fetch()` in
  `script.js` — no server code of our own.
- Hosting: **Netlify**, auto-deploying from this repo's `master` branch on every push.
- Domain: `camarazumbi.com.br`, DNS pointed at Netlify.

## Repo layout

```
/
├── index.html                 Main site — all page content, one file
├── styles.css                 Main site styles (CSS custom properties at the top)
├── script.js                  Main site behavior: mobile nav, scroll effects,
│                               smooth-scroll anchors, contact form submit (Web3Forms)
├── images/                    Main site images (logos, partner logos, hero photo)
├── fonts/                     NOT currently used by index.html (see note below)
├── *.pdf                      Manuals, regulation, livretos linked from the page
├── archive/                   Old snapshots / source zips, not part of the live site
├── HANDOFF.md                 Ownership, accounts, domain/DNS, pending items
└── blog/
    ├── index.html             Blog home — "Publicações" and "Na Imprensa" sections
    ├── styles.css             Blog styles + embedded fonts/photos (base64)
    ├── script.js              Blog behavior: mobile nav, reading-progress bar, animations
    ├── README.md              How to add a new blog post or press-coverage card
    └── publicacoes/           One HTML file per long-form article, plus source PDFs
```

**Note on `/fonts`:** the two font files at the project root
(`Berthold Akzidenz Grotesk Extended.otf`, `HackneyPersonalUseOnly.ttf`) are **not**
referenced anywhere in `index.html` or `styles.css` — there's no `@font-face` rule
pointing at them. They appear to be leftover from an earlier version of the site. The
blog uses its own copies of these same typefaces, embedded as base64 in
`blog/styles.css`, unrelated to this folder. Don't assume the root `/fonts` folder is
live anywhere before deleting or replacing it — check first.

## Working on it locally

No install, no build. Just open the file:

- **VS Code + Live Server extension**: right-click `index.html` (or `blog/index.html`)
  → "Open with Live Server". This gives you hot-reload and correct relative paths.
- Or just double-click `index.html` in a file browser — most things work, but
  fetch-based features (the contact form) and some relative paths behave better served
  over `http://` than `file://`.

There's no test suite and no linter configured. Changes are verified by eye in a
browser — check both desktop and a real phone (or responsive dev tools) before pushing,
since this site has been through several mobile-specific nav bugs (see git history).

## How content is organized

Everything in `index.html` is one long file, sectioned with HTML comments
(`<!-- HERO -->`, `<!-- BENEFÍCIOS -->`, etc.) — search for the comment to jump to a
section. Section anchors (`#camara`, `#quem-somos`, `#beneficios`, `#acionar`,
`#servicos-associados`, `#contato`) are used both for the nav links and for
`data-servico` pre-selection on the contact form.

Colors, spacing tokens etc. live as CSS custom properties at the top of `styles.css`:

```css
:root {
  --marrom: #1E3356;   /* primary navy */
  --laranja: #C9A050;  /* gold accent */
  --offwhite: #F0EDE9;
}
```

The blog has its own, separate palette in `blog/styles.css` (`--marinho`, `--dourado`,
`--creme`, etc.) — the two stylesheets are entirely independent; nothing is shared
between the main site and the blog except the general navy/gold brand feel.

For adding blog posts or press-coverage cards, follow `blog/README.md` — it documents
the exact markup pattern (`pub-card` / `src-card` / `clip-card`) to copy.

## Mobile navigation

Both the main site and the blog have a hamburger-menu pattern for screens
`≤ 960px` (`.nav-toggle` button + `.nav-links` slide-down panel, wired up in each
page's `script.js`). This was added and iterated on after several real-device bugs —
if you touch nav CSS, test on an actual iPhone in Safari before shipping, not just
desktop responsive mode. Two specific gotchas already hit and fixed once, watch for
regressions:

- The main site's desktop `.nav-links` rule centers itself with
  `transform: translateX(-50%)`; the mobile override must explicitly reset
  `transform: none` or the slide-down panel only covers half the screen.
- The blog's nav used to be `position: fixed`, which has a known iOS Safari bug where
  it renders detached from the true top of the viewport. It's `position: sticky` now —
  don't change it back without testing on an iPhone.

## Deployment

Push to `master` → Netlify picks it up automatically and redeploys (typically live
within 1–3 minutes). There is no staging environment and no CI checks — what you push
is what goes live. See `HANDOFF.md` for who has access to the Netlify project, the
GitHub repo, and the domain's DNS.

## Contact form

`index.html`'s `#contato-form` submits via `fetch()` to Web3Forms
(`https://api.web3forms.com/submit`) using an access key hardcoded in `script.js`. On
success/failure it swaps the form's HTML for a message; on network failure it points
the user at `elisa.lucena@faleck.com.br` as a manual fallback. See `HANDOFF.md` for who
owns the Web3Forms account tied to that access key.

## Known stale/leftover items

- `archive/` — old font source zips and a backup copy of a previous `index.html`. Not
  linked from the live site, safe to ignore or delete.
- `.vercel/` (if present locally, gitignored) — leftover from an earlier, abandoned
  attempt to host on Vercel before the project settled on Netlify. Not part of the repo.
- `camara-zumbi-palmares.zip`, `images/carrefour-adere.png` — working files dropped
  into the project root during handoffs of assets in chat; not referenced by any page.
  Safe to delete once confirmed unused.
