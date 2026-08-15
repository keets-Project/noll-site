# noll-site

The public website for **Noll** — the info page, the privacy policy and the
user guide, served via GitHub Pages.

## THIS REPOSITORY IS PUBLIC

The first and only public repository in the Noll project. **Nothing may be
committed here that cannot stand publicity.** No internal notes, no status
documents, no evidence files, no databases, no keys, no fixture data beyond
the rendered screenshots below. Everything else about Noll lives in the
private repositories (`noll-app`, `noll-server`, `noll-docs`) and stays there.

## What lives here

| File | Maintained how |
|---|---|
| `index.html` | By hand, here |
| `privacy.html` | By hand, here. English is normative, Swedish is a translation. Bump "Last updated" + version on every content change |
| `noll-guide.html` | **Do not edit here.** The hand-written master lives in `noll-docs/noll-guide.html`; `dart run tool/generate_guide.dart` (in `noll-app`) copies it here, and `guide_web_drift_test.dart` fails if the two differ |
| `screenshots/` | **Do not edit here.** Copied from `noll-docs/screenshots/` by the same generator run; same drift test |
| `fonts/` | Self-hosted woff2 (latin subset), SIL Open Font License 1.1: Space Grotesk, Source Serif 4, JetBrains Mono. Downloaded from Google Fonts 2026-08-16; no visitor ever contacts a third party |

The site is static, has no build step, and fetches nothing from any third
party — no CDN fonts, no analytics, no scripts. It lives the way the app
teaches.

## Publishing

GitHub Pages, deploy from branch `main`, root. The privacy policy URL used in
Play Console is:

```
https://keets-project.github.io/noll-site/privacy.html
```
