# How it works

## 📄 The pages

`index.html` at the root only redirects to the home page: GitHub Pages serves the repository root, and the site lives in `pages/`.

| Page | Content |
| --- | --- |
| `pages/accueil.html` | Home: the illustrations of the brand around the logo, the rental pitch, the steps of a rental |
| `pages/materiel.html` | Catalogue by category (audio, video, streaming...) with cards, a small image carousel per product and a detail view |
| `pages/a-propos.html` | About the company |
| `pages/contact.html` | Phone, e-mail and social blocks with a copy-to-clipboard interaction, and a contact form (front-end only) |
| `pages/cgv.html`, `conditions-utilisation.html`, `mentions-legales.html`, `politique-confidentialite.html`, `politique-cookies.html` | Legal pages |

Every page shares the same header (logo, navigation) and footer (social links, legal links). The pages are in French (`lang="fr"`).

## 🎨 The stylesheets

* `css/base.css`: the typefaces of the brand book (`@font-face` on `fonts/Tusker.otf` and `fonts/Aeonik.ttf`), the palette, the resets and the shared typography.
* `css/menu.css`, `css/footer.css`: header and footer.
* `css/<page>.css`: one stylesheet per page.

The stylesheets follow [stylelint-config-standard](https://github.com/stylelint/stylelint-config-standard), with the PascalCase ids of the 2024 markup allowed and the legacy `(min-width: ...)` media query notation kept for browser support.

## ⚙️ The scripts

Small vanilla scripts, one per page that needs it: `js/footer-fadein.js` reveals the footer on scroll, `js/contact.js` copies the contact details to the clipboard, `js/materiel.js` drives the catalogue carousels and the detail view, `js/accueil.js` and `js/a-propos.js` handle the animations of their page. They pass ESLint with the recommended rules and the browser globals.

## 🖼️ The assets

* `images/`: the logo, the illustrations of the brand, the product pictures and the social icons (22 files, 1.8 MB in total).
* `fonts/`: the two typefaces of the brand book.
* `docs/img/`: the screenshots and the brand book extracts used by the README and the presentation.
* `Brandbook.pdf`: the client's brand book.

File names are ASCII kebab-case: the accented names of the 2024 version (`Matériel.html`, `MentionsLégales.html`) broke the URLs on GitHub Pages. `npm run check` enforces it.

## 🗂️ Repository structure

```text
blockrose-equipment-rental/
├── index.html                    redirect to pages/accueil.html
├── pages/                        the nine pages
├── css/                          base, menu, footer and one stylesheet per page
├── js/                           interactions
├── images/, fonts/               assets of the brand
├── scripts/check-site.mjs        consistency check (npm run check)
├── docs/                         presentation (French) and screenshots
├── .github/                      workflows, templates, Dependabot
└── package.json                  linters, pinned versions
```
