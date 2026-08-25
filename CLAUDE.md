# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## REGRAS INVIOLÁVEIS

1. **As chaves de `localStorage` nunca mudam de nome sem migração explícita**: `guava_state_v1`
   (`LS_STATE`), `guava_cfg_v1` (`LS_CFG`), `guava_welcome_v1` (`LS_WELCOME`) e `guava_fotos_v1`
   (`LS_FOTOS`). Renomear qualquer uma delas descarta silenciosamente os dados do usuário no próximo
   deploy. Se for estritamente necessário mudar uma chave, é preciso ler a chave antiga, migrar o
   conteúdo para a nova e só então (opcionalmente) remover a antiga — nunca trocar o nome sem esse passo.
2. **Vanilla JS, zero dependências externas.** Sem framework, sem bundler, sem `package.json`. Não
   adicione nenhum script/CDN novo (nem sequer um utilitário pequeno) sem aprovação explícita do usuário.
   As únicas dependências externas hoje (Firebase JS SDK, pdf.js, xlsx.full.min.js, todas carregadas sob
   demanda de CDN) já foram aprovadas — não conte isso como precedente para adicionar outras.
3. **Toda mudança de schema exige atualizar `migrarEsquema()`**, preservando todos os dados existentes do
   usuário. Campos novos entram com default seguro (ex.: `null`) para itens antigos — nunca inventar valor
   para dado ausente. Bump `state.schema`/`GUAVA_VERSION` quando aplicável.
4. **Compatibilidade com iOS Safari é requisito.** Evite APIs/sintaxe não suportadas nesse engine (WebKit);
   teste mentalmente (ou peça teste real) contra Safari mobile antes de considerar uma mudança pronta,
   especialmente em áudio/mídia, `localStorage`, PWA (`apple-mobile-web-app-*`) e leitura de arquivo.
5. **Ao corrigir um bug, identifique a causa-raiz antes de escrever código.** Não aplique patches
   superficiais (silenciar erro, adicionar `try/catch` genérico, esconder sintoma) sem antes entender por
   que o bug ocorre.
6. **Responda sempre em português brasileiro, de forma direta e técnica.** Sem rodeios, sem enchimento.

## Project overview

Guava ("Sua organizada, orçamento com visão de futuro, escore comportamental...") is a mobile-first personal
finance / budgeting web app in Brazilian Portuguese, with a projection score, gamified savings goals, and an
AI chat copilot ("GuavAI") that can read invoices/statements (photo, PDF, CSV/XLSX) and propose transactions.

## Repository shape

This repo is a **single static HTML file**: `index.html` (~5,850 lines, all markup/CSS/JS inline in one
`<script>` tag). There is no `package.json`, no build tool, no bundler, no test suite, and no linter
configured — everything ships as-is.

- **Run it locally**: just open `index.html` in a browser, or serve the directory with any static file
  server (e.g. `python3 -m http.server`) — there is no build/compile step.
- **There are no test, lint, or build commands** in this repo. Verify changes by loading the page in a
  browser and exercising the relevant flow manually.
- Changes are made directly to `index.html`; git history shows a flat pattern of "Update index.html"
  commits (no branching workflow, no CI config present).

## Architecture

### Single global-state SPA (no framework, no modules)

The whole app is one `<script>` with global mutable variables (`state`, `cfg`, `tab`, `fb`, ...) and plain
functions. There is no component tree: `render()` (search for `function render(`) sets `app.innerHTML` to
the output of one `view*()` function chosen by the current `tab` string (`"inicio"`, `"proj"`, `"despesas"`,
`"add"`, `"config"`, `"metas"`, `"mais"`, etc.). `view*()` functions return big HTML template-literal
strings.

Since there's no virtual DOM/event delegation framework, interactive elements are wired with inline
`onclick="_g.metodo(...)"` attributes. `window._g = G` (a single global object, populated throughout the
file with `G.algumaCoisa = (...) => {...}`) is the app's public API surface reachable from those inline
handlers. When adding a new interactive control, expose its handler on `G`, not as a bare global function.

### Persistence: localStorage with fixed keys + optional Firebase sync

- `LS_STATE = "guava_state_v1"`, `LS_CFG = "guava_cfg_v1"`, `LS_WELCOME = "guava_welcome_v1"` — **these key
  names must never change**; localStorage is per-origin+key, so renaming a key silently discards all user
  data on next deploy (see the comment block above their declaration).
- `state` holds `renda` (income), `metaPct`, `horizonte`, `itens` (expenses — `natureza` is one of
  `ordinaria`/`estimada`/`eventual`/`parcela`), `receitas`, `objetivos` (goals), `incentivos` (events),
  `serieHistorica` (daily snapshots for score recalibration), `pagosMes`.
- `carregarLocal()`/`salvarLocal()` merge saved data over the in-code defaults and run `migrarEsquema()`
  (a versioned, additive-only schema migration — never invent data for missing fields, leave `null`).
  Photos are stored in a **separate** localStorage bucket, deliberately kept out of the synced document.
- Firebase (Firestore) sync is optional and configured from inside the app (⚙️ Configurar). When enabled,
  writes are debounced (600ms) through `gravarFirebase()`. The merge rule on login (`iniciarFirebase()`) is
  a deliberate "golden rule": local and cloud data are only *summed* when the cloud doc is empty (first
  migration from an anonymous user); otherwise the cloud is the source of truth and replaces local state.
  Duplicate detection across merges uses content-based "signatures" (`_assinaturaItem`/`_assinaturaReceita`
  — normalized name + value + natureza), not IDs, since re-imports/merges can produce different IDs for the
  same real-world transaction.
- Bump the `GUAVA_VERSION` string constant when making changes worth tracking in the loaded build (it's a
  visible stamp used to confirm which build is running).

### GuavAI: local-first parsing, cloud AI as fallback, propose-then-confirm actions

- Typed/pasted text is always parsed **locally first** (`parseLocal()`, regex-based, no network cost) before
  falling back to the cloud AI function. The AI endpoint URL lives in `cfg.funcaoUrl` (defaults to
  `FUNCAO_URL_PADRAO`, a Cloud Function); the AI key itself lives server-side, never in the client.
- Free-form chat conversations POST `{pergunta, dados}` to `cfg.funcaoUrl`, where `dados` includes a
  financial summary, full catalogs of existing expenses/receitas/objetivos **with their IDs** (so the model
  can reference them for edits/deletes), a fixed `persona` system prompt, and `PROTOCOLO_ACOES` — a strict
  contract requiring the model to reply with `{"fala","titulo","acoes":[...]}` JSON (never markdown/prose)
  whenever the request implies a data mutation, using one of a fixed set of action types (`criarDespesa`,
  `excluirDespesa`, `editarDespesa`, `criarReceita`, `excluirReceita`, `criarObjetivo`, `excluirObjetivo`,
  `criarEvento`, `ajustarRenda`, `ajustarMeta`).
- **The model never mutates state directly.** `acaoDoModelo()` turns each proposed action into a pure
  function; the UI (`propostaAcoes`/`htmlProposta`) renders it as a checklist the user must explicitly
  confirm ("Aplicar o que marquei") before `salvar()` is ever called. Preserve this propose→confirm→apply
  separation when touching this code path.
- Voice input is transcribed on-device; never send raw audio to the server (stated explicitly in the app's
  privacy screen).

### Invoice/statement parser (photo, PDF, CSV/XLSX)

- PDFs are parsed **locally first** via pdf.js (loaded on demand from CDN) — `extrairTextoPDF()` extracts
  text, `parseLinhasFatura()` interprets it. Only falls back to sending `imagemBase64`/`pdfBase64` to the
  cloud AI function when local text extraction fails or the PDF is a scanned image.
- `perfilDaFatura()` detects the issuing bank (Caixa, Banco do Brasil, Nubank, Itaú, Bradesco, Santander,
  Inter) from keywords and adjusts parsing heuristics accordingly (e.g. Caixa's D/C suffix convention,
  its two-column layout that interleaves side boxes into the transaction list).
  `parseLinhasFatura()` distinguishes real transaction lines from structural noise (balances, limits,
  exchange-rate notes, summaries) and from credits/refunds/payments (which are never counted as expenses),
  and extracts installment info (`parcelaAtual`/`parcelaTotal`). `capturarTotais()` extracts the invoice's
  own declared subtotals for later auditing/cross-checking of the extraction, not as a source of new data.
- `extracaoRuim()` guards against the cloud AI "hallucinating" the generic example items from its own
  prompt instead of actually reading the image — treat this as a real failure mode when touching the AI
  fallback path.
- Nothing from the parser is committed to `state` without going through the same propose/confirm UI as
  GuavAI's other actions.

### Third-party dependencies

No package manager — everything is either inlined (Firebase JS SDK is `import()`-ed straight from
`gstatic.com`) or lazy-loaded from a CDN on first use: `pdf.js` (invoice PDF parsing) and `xlsx.full.min.js`
(spreadsheet import), both from `cdnjs.cloudflare.com`.

## Conventions

- All UI copy, code comments, and identifiers are in **Brazilian Portuguese** — keep new code consistent
  with this (variable/function names like `renda`, `despesas`, `lancar`, `salvar`, user-facing strings, etc.).
- Comments in this codebase tend to explain *why* a non-obvious heuristic/rule exists (e.g. why a given
  regex or merge rule is shaped the way it is) — match that style rather than restating what the code does.
