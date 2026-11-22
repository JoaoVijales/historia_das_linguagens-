# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file HTML site visualizing the history of programming languages as an interactive timeline. No build step, no dependencies, no package manager — open `historia_linguagens_programacao.html` directly in a browser to develop.

## Architecture

Everything lives in one file with three sections:

1. **`<style>`** — CSS-only layout using a 3-column grid (`1fr 56px 1fr`). A vertical center line is drawn with `::before`. Language families each have a dedicated color set defined as CSS classes (`fam-imperative`, `fam-oo`, `fam-functional`, `fam-scripting`, `fam-modern`, `fam-logic`, `fam-special`).

2. **`<div class="container">`** — Static HTML shell: legend, a `#detail` panel (hidden by default, shown on click), and an empty `#track` div populated entirely by JavaScript.

3. **`<script>`** — All logic is vanilla JS with no framework:
   - `langs` object — the data source. Each key is the language name; value has `year`, `fam` (family class suffix), `side` (`"left"` or `"right"`), `desc`, and `influences[]`.
   - `eras` array — defines era labels and their year ranges. Languages are bucketed into eras via `getEra()`.
   - DOM is built at runtime: era labels → `decade-row` divs → `lang-node` elements via `makeNode()`.
   - `showDetail()` / `closeDetail()` — toggle the `#detail` panel with language info; clicking the same node again closes it.

## Adding a Language

Add an entry to the `langs` object in the script:

```js
"Nome": { year: AAAA, fam: "FAMÍLIA", side: "left|right", desc: "Descrição.", influences: ["Lang A", "Lang B"] },
```

Valid `fam` values: `imperative`, `oo`, `functional`, `scripting`, `modern`, `logic`, `special`.

`side` controls which column the node appears in. Balance left/right within each era for visual symmetry.

## Adding an Era

Add an entry to the `eras` array with `{ label: "Nome", years: [início, fim] }`. Languages whose year falls outside all defined eras are automatically placed under `"Recente"`.
