# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Doç. Dr. Sercan Kantarcı için tek sayfalık Türkçe site. Müşteri bilgileri, açık işler ve geçmiş için bir üst klasördeki `MUSTERI.md` dosyasına bak. Kullanıcıya görünen tüm metinler Türkçe.

The entire site is a single self-contained file: [site/index.html](site/index.html) (inline `<style>` and `<script>`, Google Fonts as the only external dependency). No build step, package manager, or test suite. Git repo; pushing `main` publishes `site/` to GitHub Pages via [.github/workflows/pages.yml](.github/workflows/pages.yml).

## Running

```sh
python3 -m http.server -d site 8000   # then http://localhost:8000
```

## Architecture

**Editable data lives in the `AYARLAR` block** at the top of the `<script>` (`WHATSAPP_NO`, `SLOGAN`, `ADRES`, `SERVICES`). Lists are rendered from these arrays by `render*()` functions; don't hardcode them in the HTML. Any string interpolated into HTML must go through `esc()`.

**Theming:** colors are CSS custom properties on `:root`. Dark mode values are defined twice — under `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])`, and under `:root[data-theme="dark"]` — so any token change must be made in both dark blocks.

**Images** go under `site/images/`.

## Known placeholders

- `WHATSAPP_NO` is a dummy number (`905000000000`).
- Slogan, address and services are template text until the client sends real content.
