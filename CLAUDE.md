# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repo is a single static HTML file (`index.html`) — a client-side-only Progressive Web App ("Parametertool") for looking up configuration parameters of the dormakaba ED 100 / ED 250 automatic revolving/swing door drive (Firmware V3.2, Montageanleitung 059798-45532 – 10/2024). There is no backend, no build system, no package manager, and no test suite. `README.md` contains only the project name.

Everything lives in `index.html`:
- Inlined `<style>` block (lines ~16–432): dark-themed UI, CSS custom properties under `:root`.
- Inlined base64 PWA icon/manifest data URIs in `<head>` (very long lines — avoid loading them into context; use `grep`/`awk` line-length tricks or `Read` with `offset`/`limit` to skip past them, e.g. `awk '{print length, NR}' index.html | sort -rn | head` to locate them first).
- Body markup: tab UI ("Alle Parameter" list view / "KI-Suche" AI search view), API key banner/dialog.
- Inlined `<script>` block (lines ~512–1214) containing:
  - `PARAMS`: the full parameter database as a JS array of objects (`code`, `name`, `group`, `range`, `default`, `unit`, `desc`, `values[]`). This is the single source of truth for all door parameters — grouped by sections like Grundeinstellung, Fahrparameter, Sicherheitssensoren, Verriegelung, Windlast, Schließmechanik, Automatik-Funktionen, Ausgänge, Programmschalter, Service/Diagnose, Sonstiges, Sonderfunktionen, Upgrade Cards.
  - API key management (`getKey`/`saveKey`/`clearKey`/`showKeyDialog`) — the Groq API key is stored **only** in `localStorage` (key `dormakaba_groq_key`) and never sent anywhere except directly to Groq from the browser.
  - Tab switching and list rendering/filtering (`renderParamList`, `filterParams`, `buildParamCard`).
  - AI search (`doAISearch`): calls the Groq OpenAI-compatible chat completions API (`https://api.groq.com/openai/v1/chat/completions`, model `llama-3.3-70b-versatile`) directly from the client, passing the entire `PARAMS` table as context (`buildParamContext`) and requesting a JSON-formatted response `{"explanation":...,"params":[{"code":...,"relevance":...,"tip":...}]}`. Includes multi-stage fallback JSON parsing since LLM output isn't always strictly valid JSON.
  - A dynamically registered Service Worker (inline `Blob` URL, cache name `ed-params-v3`) for offline/PWA caching of the single HTML file; API calls are excluded from caching.

All UI text and content is in German, matching the target audience (installers/technicians working with dormakaba hardware).

## Development workflow

There is no build, lint, or test tooling in this repo — it's a plain HTML/CSS/JS file meant to be opened directly in a browser or served as a static file.

- **Run locally**: open `index.html` directly in a browser, or serve the directory with any static file server (e.g. `python3 -m http.server`) since the Service Worker registration requires being served over `http(s)://` (not strictly required for `file://` but recommended for realistic PWA testing).
- **No package.json, no npm scripts, no CI config exist.**
- Changes are verified by manually opening the file in a browser and exercising both tabs (parameter list + filter, and AI search — the latter requires a real Groq API key entered via the UI).

## Key conventions

- **Single-file architecture is intentional** — do not split this into multiple files/a build pipeline unless explicitly asked; the whole point is a zero-dependency, easily-shareable/deployable tool.
- **Adding or editing a parameter**: edit the corresponding object in the `PARAMS` array. Keep the German field conventions: `code` (short uppercase/mixed-case parameter mnemonic as used in the door controller's own UI), `range`, `default`, `unit`, `desc`, and optional `values` (array of `"N = Beschreibung"` strings for enumerated parameters). Preserve the `// ── SECTION (Seite NN) ──` group-header comments, which reference page numbers in the source Montageanleitung (installation manual) — keep new parameters under the correct group/page-referenced comment block.
- **Long base64 lines**: the `<head>` contains multi-KB base64-encoded PNG/manifest data URIs on single lines (currently lines 4 and 15). When reading/editing this file, avoid dumping those lines into context.
- **No secrets in code**: the Groq API key is user-supplied at runtime via the in-app dialog and stored client-side only — never hardcode an API key into the file.
