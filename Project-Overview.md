# Project overview

## 🏢 The client

Block Rose is a production equipment rental company: audio (mixing consoles, headsets, control surfaces), video and streaming gear (stream decks, cables, software licences). The project owner came with a detailed brand book and a specification for a showcase website with a catalogue.

## 📋 The brief

* **Strict respect of the brand book**: the imposed typefaces (Tusker for the headings, Aeonik for the text), the palette, the iconography and the illustration style.
* A clear interface oriented towards the user experience, responsive on phone and desktop.
* **No framework**: plain HTML, CSS and JavaScript.
* The pages a rental company needs: home, catalogue, about, contact, and the legal pages (terms of sale, terms of use, legal notice, privacy and cookie policies).

The original French presentation, with extracts of the brand book, is in [`docs/presentation-fr.md`](https://github.com/BnRomain/blockrose-equipment-rental/blob/main/docs/presentation-fr.md).

## 📦 What was delivered

| Date | Delivery |
| --- | --- |
| 2024 | The nine pages with the design system of the brand book, simple interactions and a responsive layout, presented in a [40-second video](https://youtu.be/TUHIGXEr61s). The client then interrupted the project |
| January to March 2026 | The code uploaded to GitHub with a presentation of the project |
| September 2026 | Repository brought to the standard of the other projects: ASCII file names, HTML and CSS fixes, linters, site check, CI, security and community files (see [CI/CD & automation](CI-CD-and-Automation)) |

## ⚠️ What the interruption left unfinished

* The contact details (`06 00 00 00 00`, `exemple@gmail.com`, `wa.me/tonnumero`) and the social links are placeholders.
* The contact form has no backend.
* The catalogue shows a sample of products. Two product pictures and five decorative illustrations of the home page were never delivered: their references were removed in September 2026 so that the pages have no broken image.

## 🧭 What the project taught

* Translating a theoretical brand book into concrete web components.
* Balancing creativity with strict graphic constraints.
* Structuring a first front-end project cleanly: one stylesheet per page on top of shared base, menu and footer styles.
* Adapting a layout to different screens without a framework.
