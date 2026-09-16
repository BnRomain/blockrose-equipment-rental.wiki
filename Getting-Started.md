# Getting started

## 👀 See the site

The demo is online at [bnromain.github.io/blockrose-equipment-rental](https://bnromain.github.io/blockrose-equipment-rental/). Every merge to `main` deploys it.

## 💻 Run it locally

The site is static and has no build step. Clone the repository and open `pages/accueil.html`, or serve the folder:

```bash
git clone https://github.com/BnRomain/blockrose-equipment-rental.git
cd blockrose-equipment-rental
python -m http.server 8000      # then open http://localhost:8000/
```

## 🧪 Linters and site check

Node.js 22 is only needed for the development tools, pinned in `package.json`:

```bash
npm ci
npm run lint                    # html-validate, stylelint and ESLint
npm run check                   # scripts/check-site.mjs
```

| Command | What it checks |
| --- | --- |
| `npm run lint:html` | `index.html` and the pages of `pages/` with html-validate (recommended rules, no inline style) |
| `npm run lint:css` | The stylesheets with stylelint-config-standard |
| `npm run lint:js` | `js/` and `scripts/` with ESLint (recommended rules) |
| `npm run check` | Every stylesheet, script, image and page referenced by the pages exists, file names are ASCII, every image stays under 700 kB |

To check the Markdown files like the CI does:

```bash
npx markdownlint-cli2
lychee --offline --include-fragments .
```

## 🖼️ Add a product to the catalogue

1. Save its pictures in `images/` with ASCII kebab-case names, under 700 kB.
2. Copy a `.card` block of `pages/materiel.html` in the right category: one `<img class="carousel-image">` per picture, one `<span class="dot">` per picture in `.carousel-dots`, then the title and the description in `.card-body`.
3. Run `npm run lint` and `npm run check`.
