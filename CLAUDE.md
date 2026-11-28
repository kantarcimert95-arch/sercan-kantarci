# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Doç. Dr. Sercan Kantarcı (Mert'in abisi; kadın hastalıkları ve doğum uzmanı, SBÜ İzmir Tepecik Eğitim ve Araştırma Hastanesi) için tek sayfalık, iki dilli (Türkçe/İngilizce) kişisel akademik ve bilgilendirme sitesi. Sosyal medya profillerinden verilecek ana adres olması amaçlanıyor. Proje bilgileri, açık işler ve geçmiş için bir üst klasördeki `MUSTERI.md` dosyasına bak.

The entire site is a single self-contained file: [site/index.html](site/index.html) (inline `<style>` and `<script>`, Google Fonts as the only external dependency: Fraunces + Manrope). No build step, package manager, or test suite. Git repo; pushing `main` publishes `site/` to GitHub Pages via [.github/workflows/pages.yml](.github/workflows/pages.yml).

## Running

```sh
python3 -m http.server -d site 8000   # then http://localhost:8000  (?lang=en forces English)
```

## Architecture

**Editable data lives in the `AYARLAR` block** at the top of the `<script>`. Bilingual fields are `{ tr: "...", en: "..." }`; `t()` picks the current language.
- `KISI`: name, title, specialty, institution, address, optional `eposta` (academic/press contact) and `foto` (empty = "SK" monogram)
- `YALE`: `goster` shows the Yale band; `simdi: true` also shows the hero "Şu anda" card, the facts row and the MHRS note in the FAQ. Set `simdi: false` when he is back: the band switches to past tense.
- `HAKKINDA` (bio paragraphs, `{yayin}` / `{ilkYil}` are filled from the data), `ALANLAR` (focus-area cards), `YAYINLAR` (publications), `PROFILLER` (academic links), `SOSYAL` (social links), `SSS` (FAQ), `GUNCELLEME`
- `METIN`: every fixed UI string in both languages. `*_title` keys may contain `<em>` and are injected with `data-i18n-html`; everything else uses `data-i18n` (textContent).

Counts in the hero, cards, chips and bio are computed from `YAYINLAR`; never type a number into the text. Each publication's `alan` array must use `ALANLAR[].id` values; clicking a card or chip filters by it. New publications go at the top of `YAYINLAR` (newest first). `ilk: true` marks first-author papers.

Lists are rendered by `render*()` functions; don't hardcode them in the HTML. In the HTML, `data-k="field"` gets text from `KISI`, `data-i18n` / `data-i18n-html` from `METIN`, `data-ico="name"` gets an icon from `ICONS`. Any data string interpolated into HTML must go through `esc()`. Language: `?lang=` param > `localStorage.dil` > browser language (tr → Turkish, anything else → English).

**Theming:** colors are CSS custom properties on `:root`. Dark mode values are defined twice — under `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])`, and under `:root[data-theme="dark"]` — so any token change must be made in both dark blocks. The Yale band is dark in both themes and overrides `--warm` locally.

**Images** go under `site/images/`. A portrait should be vertical (4:5 on desktop; the frame becomes 1:1 on phones), set via `KISI.foto`.

## Content rules (health information and advertising)

He works at a public hospital; the site is informational, not a private-practice ad. In Türkiye physician advertising is restricted (Tıbbi Deontoloji Nizamnamesi, TTB meslek etiği kuralları):
- No prices, campaigns, "en iyi", "garantili", "ağrısız" or any outcome promise
- No patient testimonials, ratings, before/after images
- Appointments only via MHRS / ALO 182; the site never collects patient data or offers online consultation
- FAQ answers stay general and end in "decided after examination"; the "genel bilgilendirme amaçlıdır" footer and the 112 notice stay
- Yale is described only as "üç aylık araştırma görevi"; no Yale logo or title he hasn't confirmed

## Known placeholders

See `MUSTERI.md` → Açık işler. In short: no photo (monogram), bio/FAQ texts are drafts awaiting his approval, social links and ORCID empty (hidden), publication list compiled from PubMed/DergiPark name searches and not yet checked by him.
