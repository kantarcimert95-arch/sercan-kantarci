# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Doç. Dr. Sercan Kantarcı (Mert'in abisi; kadın hastalıkları ve doğum uzmanı, SBÜ İzmir Tepecik Eğitim ve Araştırma Hastanesi) için tek sayfalık, iki dilli (Türkçe/İngilizce) kişisel akademik ve bilgilendirme sitesi. Sosyal medya profillerinden verilecek ana adres olması amaçlanıyor. Proje bilgileri, açık işler ve geçmiş için bir üst klasördeki `MUSTERI.md` dosyasına bak.

The site is two files: [site/index.html](site/index.html) (design, UI strings and code; inline `<style>` and `<script>`) and [site/icerik.json](site/icerik.json) (all content), plus images. index.html fetches icerik.json on every visit (`?t=` cache-buster) so content edits show up as soon as GitHub Pages deploys. (Google Fonts as the only external dependency: Fraunces + Manrope). No build step, package manager, or test suite. Git repo; pushing `main` publishes `site/` to GitHub Pages via [.github/workflows/pages.yml](.github/workflows/pages.yml).

## Running

```sh
python3 -m http.server -d site 8000   # then http://localhost:8000  (?lang=en forces English; file:// won't work, icerik.json is fetched)
```

## Architecture

**All content lives in `site/icerik.json`** (Sercan edits it from his claude.ai panel; see `../MUSTERI.md` → Panel). Keys: Bilingual fields are `{ tr: "...", en: "..." }`; `t()` picks the current language.
- `KISI`: name, title, specialty, institution, address, optional `eposta` (academic/press contact) and `foto` (empty = "SK" monogram)
- `YALE`: `goster` shows the Yale band; `simdi: true` also shows the hero "Şu anda" card, the facts row and the MHRS note in the FAQ. Set `simdi: false` when he is back: the band switches to past tense.
- `HAKKINDA` (bio paragraphs; `{yayin}`, `{ilkYil}`, `{kitap}`, `{bildiri}` are filled from the data), `KARIYER` (CV timeline; `simdi` = ongoing, `yale` = follows `YALE.simdi`), `SERTIFIKA`, `ALANLAR` (focus-area cards), `YAYINLAR` (peer-reviewed publications), `KITAP` (book chapters), `BILDIRI` (oral presentations), `PROFILLER` (academic links), `SOSYAL` (social links), `SSS` (FAQ), `GUNCELLEME`
- `TANITIM`: the hero sentence under his name. In index.html, `METIN` holds every fixed UI string in both languages. `*_title` keys may contain `<em>` and are injected with `data-i18n-html`; everything else uses `data-i18n` (textContent).

Counts in the hero, cards, chips, tabs and bio are computed from `YAYINLAR` / `KITAP` / `BILDIRI`; never type a number into the text. Publications = Sercan's CV plus 8 papers he confirmed (found on PubMed/DergiPark); don't add a paper he hasn't confirmed. The CV's congress abstract book is deliberately left out. Each publication's `alan` array must use `ALANLAR[].id` values; clicking a card or chip filters by it (and switches to the Articles tab). New publications go at the top of `YAYINLAR` (newest first). `ilk: true` marks first-author papers. `doi` / `pmid` are optional; without a DOI the title is plain text.

The publications section has three tabs (`#tabs`, `setTab()`): articles (filter chips + search), book chapters, oral presentations. On phones (≤620px) the tabs become wrapping pills.

Lists are rendered by `render*()` functions; don't hardcode them in the HTML. In the HTML, `data-k="field"` gets text from `KISI`, `data-i18n` / `data-i18n-html` from `METIN`, `data-ico="name"` gets an icon from `ICONS`. Any data string interpolated into HTML must go through `esc()`. Language: `?lang=` param > `localStorage.dil` > browser language (tr → Turkish, anything else → English).

**Theming:** colors are CSS custom properties on `:root`. Dark mode values are defined twice — under `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])`, and under `:root[data-theme="dark"]` — so any token change must be made in both dark blocks. The Yale band is dark in both themes and overrides `--warm` locally.

**Images** go under `site/images/`. `sercan-kantarci.jpg` is the portrait (from his CV, 880px wide; frame is 3:4 with `object-position: 50% 30%`), set via `KISI.foto`. `paylasim.jpg` (1200×630) is the social share image; `og:image` / `og:url` use absolute GitHub Pages URLs, update them if a custom domain is connected. During the preview period the page has `<meta name="robots" content="noindex, nofollow">`; remove it once Sercan approves the texts. Personal phone number and birth year from his CV must not go on the site.

## Content rules (health information and advertising)

He works at a public hospital; the site is informational, not a private-practice ad. In Türkiye physician advertising is restricted (Tıbbi Deontoloji Nizamnamesi, TTB meslek etiği kuralları):
- No prices, campaigns, "en iyi", "garantili", "ağrısız" or any outcome promise
- No patient testimonials, ratings, before/after images
- Appointments only via MHRS / ALO 182; the site never collects patient data or offers online consultation
- FAQ answers stay general and end in "decided after examination"; the "genel bilgilendirme amaçlıdır" footer and the 112 notice stay
- Yale is described as in his CV: "Yale School of Medicine, 3-month visiting period (2026–2027)"; no Yale logo, no title he hasn't written himself

## Known placeholders

See `MUSTERI.md` → Açık işler. In short: bio is rewritten from his CV's "Interest" text and the FAQ/area texts are drafts awaiting his approval; social links and ORCID empty (hidden); FAQ awaiting his review; two publications lack a DOI and one lacks a journal name; page is noindex until approval.

## Editing workflow

- Content change (texts, lists, publications, links) → edit `site/icerik.json` only; keep `tr`/`en` pairs in sync and keep `{yayin}`-style placeholders in HAKKINDA.
- Design or layout change → `site/index.html`.
- Test before pushing: `NODE_PATH="$HOME/Library/Application Support/TmolosKreatif/site-test/node_modules" node ../../../scripts/site-test.js site/index.html` must print TAMAM (360px/1440px, light/dark, no overflow, no JS errors, content loaded).
- Pushing `main` publishes in about a minute.
