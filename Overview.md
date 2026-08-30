[← Back to Home](Home)

# CopyBot (copy-editor-ai) — Developer Handbook

> Documentation for the development team inheriting the CopyBot codebase.
> Covers the architecture, the full processing pipeline, a service inventory,
> a reusability assessment for the new OpenEditor project, and an end-to-end
> pipeline flowchart.

---

## 1. Codebase Overview

### 1.1 Purpose

CopyBot is a **Flask web application that copy-edits academic manuscripts** submitted to the *Journal of University Teaching & Learning Practice* (JUTLP). An editor (or author) uploads a `.docx` manuscript; the app:

- validates the document against the JUTLP template and guidelines,
- checks citations and references for APA 7 consistency (verifying entries against the **CrossRef** API where possible),
- applies Australian English spelling/style corrections,
- runs an **OpenAI-assisted editorial review** for higher-level writing feedback, and
- returns a reviewed `.docx` containing **Word comments and tracked changes**, named like `FirstAuthorLastName_JUTLP_Year_CopyEdit1.docx`.

**Who it's for:** JUTLP editorial staff (journal editors/copy-editors). Access is gated by a shared app password; acronym rules have a separate admin password. The frontend can also be embedded in the OAPA WordPress site via CORS-enabled API endpoints.

### 1.2 Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.x (`.python-version`) |
| Web framework | Flask + gunicorn (production), flasgger (Swagger/OpenAPI docs), flask-cors, flask-limiter |
| DOCX processing | `python-docx` (high-level), `lxml` (raw OOXML manipulation of `word/document.xml`, tracked changes `w:ins`/`w:del`, comments), `docx2python` |
| AI | OpenAI Python SDK (`gpt-5.4-mini` by default) |
| Spell checking | `pyspellchecker` |
| Reference verification | `requests` → CrossRef API (`https://api.crossref.org/works`), with an on-disk JSON cache |
| Config | `python-dotenv`, environment variables |
| Deployment | Railway (gunicorn via `Procfile`), single worker × 8 threads |

### 1.3 Folder Structure

| Path | Purpose |
|---|---|
| `app/main.py` | Flask app: auth gate, routes, upload/download API, session management, background processing threads, Swagger spec |
| `app/cli_copybot.py` | CLI entry point (`copybot --analyse FILE [--build] [--output FILE]`) — analysis-only or build mode |
| `app/__init__.py` | Package marker |
| `app/pipelines/feedback_gen_pipeline.py` | **The main processing pipeline** (`doc_analysis_pipeline`) — orchestrates every stage from normalisation to final output |
| `app/services/` | ~50 focused modules: validators, reference checks, formatting/grammar corrections, output generation (see §3) |
| `app/services/ai/` | OpenAI integration: `llm_client.py`, `prompt_builder.py`, `editorial_review_service.py` |
| `app/domain/` | JUTLP-specific domain data: canonical template, guidelines, editorial examples, style map JSON, sample template `.docx`, shared models |
| `app/data/acronyms.json` | Persistent acronym allow-list (seeded; overridable via `ACRONYM_DB_PATH`) |
| `app/templates/` | Jinja HTML: `login.html`, `index.html` (upload UI), `acronyms.html` (admin page) |
| `app/static/` | CSS, JavaScript, logo |
| `tests/` | Large pytest suite (~60 files): unit tests per service plus inspection/debug scripts |
| `copybot` | Shell wrapper script for the CLI |
| `oapa/` | systemd service unit + setup script for a Linux VM deployment variant |
| `.github/` | CI workflows |
| `Procfile` | Railway start command: `web: gunicorn --workers 1 --threads 8 --timeout 120 --bind 0.0.0.0:$PORT app.main:app` |
| `run_demo.py`, `try_ingestion.py` | Local experimentation/debugging scripts |
| `ruff.toml` | Linter configuration |

### 1.4 Entry Points

**Web app**

```bash
pip install -r requirements.txt
cp .env.example .env          # add OPENAI_API_KEY
python app/main.py            # dev server on http://127.0.0.1:5008
```

In production, gunicorn starts `app.main:app` (see `Procfile`). On startup the app configures ProxyFix, upload limits, CORS, rate limiting, and the password gate (`@app.before_request` redirects unauthenticated users to `/login`; `/apidocs`, `/static`, etc. stay public).

**HTTP API** (Swagger docs at `/apidocs/`)

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/upload` | POST | Upload `.docx`, spawn background analysis thread, return `session_id` |
| `/api/results/<session_id>` | GET | Poll progress/results (202 while processing) |
| `/api/download/<session_id>` | GET | Download the reviewed `.docx` |
| `/api/cancel/<session_id>` | POST | Request cooperative cancellation |
| `/api/jutlp-articles` | GET | Rotating feed of published JUTLP articles (UI decoration) |
| `/api/acronyms` | GET/POST | List / add acronym rules |
| `/api/acronyms/<key>` | DELETE | Delete an acronym rule |
| `/settings/acronyms` | GET | Acronym admin page (extra admin password when configured) |

**CLI**

```bash
copybot --analyse manuscript.docx              # analysis only, prints plans
copybot --analyse manuscript.docx --build      # also writes the reviewed docx
copybot --analyse manuscript.docx --build --output out.docx
```

Build mode runs Sam's front-page builder (`build_edited_document`), then reference checking, then adds reference comments. Analysis mode prints title/author/abstract/keywords/citation/body plans.

### 1.5 Environment Variables

| Variable | Required | Purpose |
|---|---:|---|
| `OPENAI_API_KEY` | Yes (for LLM features) | Enables OpenAI editorial review & body LLM edits |
| `OPENAI_MODEL` | No | Defaults to `gpt-5.4-mini` |
| `OPENAI_TEMPERATURE` | No | Defaults to `0.2` |
| `OPENAI_MAX_TOKENS` | No | Defaults to `16384` |
| `APP_PASSWORD` | Prod | Shared login password; blank disables auth (dev convenience) |
| `SECRET_KEY` | Prod | Flask session signing key (ephemeral if unset) |
| `MAX_UPLOAD_MB` | No | Upload size cap (default 16 MB → `MAX_CONTENT_LENGTH`) |
| `MAX_WORD_COUNT` | No | Whole-document word-count gate (default 10000) |
| `ANALYSIS_TIMEOUT_SECONDS` | No | Hard ceiling per analysis (default 600s) |
| `RATE_LIMIT_DEFAULT` | No | Default rate limit (default `200 per day; 60 per hour`) |
| `RATE_LIMIT_UPLOAD` | No | Upload endpoint limit (default `10 per hour`) |
| `CORS_ALLOWED_ORIGINS` | No | Comma-separated origins allowed on `/api/*` (e.g. OAPA WordPress) |
| `ACRONYM_ADMIN_PASSWORD` | No | Second gate for editing acronym rules |
| `ACRONYM_DB_PATH` | No | Path for persistent acronym store (Railway volume); defaults to bundled JSON |
| `FLASK_ENV` | No | `development` relaxes secure-cookie flags |

### 1.6 Deployment

- **Primary:** Railway. Uses the `Procfile`; env vars set in the dashboard; changing `APP_PASSWORD`/secrets triggers a redeploy (~30 s).
- Single gunicorn **worker with 8 threads** — in-memory rate limiting relies on this; scaling to multiple workers would require Redis-backed limiter storage.
- `ProxyFix` trusts Railway's `X-Forwarded-*` headers so per-IP rate limiting sees real client IPs.
- Sessions/results are held **in memory** (`_sessions` dict) and output files in temp dirs — no external database.
- **Secondary:** `oapa/setup.sh` + `oapa/copyeditor.service` deploy the same app as a systemd service on a Linux VM.

---

## 2. Processing Pipeline Flow

The journey below traces a `.docx` from upload to download. The heart is
`doc_analysis_pipeline()` in `app/pipelines/feedback_gen_pipeline.py`.

### Stage A — Upload & guards (`app/main.py`, `/api/upload`)

1. Auth gate (`@app.before_request`), rate limiting (`@limiter.limit`), file-type check (`.docx` only).
2. File saved to a fresh temp dir; whole-document word count checked against `MAX_WORD_COUNT`.
3. Output filename pre-computed via `output_filename.build_output_filename` (`FirstAuthor_JUTLP_Year_CopyEditN.docx`).
4. A `session_id` (UUID) is registered in `_sessions`; a daemon thread runs the pipeline with a `progress_callback` that enforces cooperative cancellation and the `ANALYSIS_TIMEOUT_SECONDS` deadline. Client polls `/api/results/<id>` (202 → 200).

### Stage B — Phase 0: Normalisation (`document_normalisation_services.normalise_docx`)

A working copy is created that:
- accepts/strips author-supplied tracked changes,
- strips run-level colour and highlighting,
- deletes leftover "Guidance Notes" template paragraphs and blank paragraphs.

All later stages read the normalised copy so validators and the LLM see a clean baseline. A `NormalisationReport` records what was stripped (surfaced later as a summary comment + sidecar file).

### Stage C — Phase 1: Parallel deterministic analysis (ThreadPoolExecutor, 2 workers)

| Task | Service | What it does |
|---|---|---|
| Template validation | `jutlp_validator.validate` | Checks required sections, section order, method/discussion subsections, front page (FP rules), figures, tables against the JUTLP canonical template (`app/domain/`) |
| Reference check | `reference_checker.check_and_report` | Extracts the reference list, parses each entry, verifies against **CrossRef** (`_query_crossref`, cached at `app/services/.crossref_cache.json`), flags unverifiable/suspicious/misformatted entries, returns structured results used downstream |

### Stage D — Phase 2: LLM editorial review (`ai/editorial_review_service.run_editorial_review`)

Receives both deterministic results. Internally: `prompt_builder.build_prompts` builds system+user prompts (front-page extraction, flagged results, section text), `llm_client.call_llm_json` calls OpenAI. Returns structured notes (severity, message, suggestion, section) plus structural false-positive verdicts used to downgrade validator findings.

### Stage E — Phase 3: Document assembly

1. Validator results with rule IDs prefixed `FP` are filtered out (Sam's pass handles them as tracked changes instead of duplicate comments).
2. `output_generation.generate_commented_docx` writes the base reviewed docx: validator comments, reference-issue comments (`REFERENCE_ISSUE_SUMMARY_PREFIX` summary comment), and LLM notes as Word comments anchored to paragraphs.
3. If normalisation changed anything, `add_document_summary_comment` adds one summary comment and a per-strip audit sidecar is written next to the output.
4. **Sam's front-page pass** — `output_generation_samfix.build_edited_document` rewrites front-page items (title/authors/abstract/keywords/citation) as tracked changes. Duplicate Sam-vs-validator comments are removed (`_remove_duplicate_sam_comments`, ≥5-word overlap heuristic).

### Stage F — Sequential correction passes (each wrapped in try/except recording into `stage_errors`)

All passes share a monotonically increasing tracked-change id counter (`next_lang_id = _max_revision_id() + 1`) to avoid `w:id` collisions that Word silently mishandles. Order matters — earlier passes rewrite text that later passes then inspect:

| # | Pass | Service | Output |
|---|---|---|---|
| 1 | Headings | `heading_corrections.apply_heading_corrections` | Tracked changes: strip leading numbers, rename non-canonical sections to JUTLP labels ("Findings"→"Results") |
| 2 | AU spelling | `language_corrections.apply_au_spelling_corrections` | Tracked changes: US→AU English |
| 3 | Numbers | `number_word_corrections.apply_number_word_corrections` | Tracked changes: spell out whole numbers 0–9 in prose |
| 4 | Abbreviations | `abbreviation_corrections.apply_abbreviation_corrections` | Tracked changes: `e.g.`/`i.e.` comma fixes, `Fig. N`→`Figure N` |
| 5 | Spell check | `spell_checker.apply_spell_corrections` | High-confidence typos → tracked changes; ambiguous → comments |
| 6 | Acronyms | `acronym_corrections.apply_acronym_corrections` | Consolidated comment per acronym not introduced as "full term (ACRO)" in its zone; known expansions get tracked-change rewrites |
| 7 | Decimals | `decimal_corrections.apply_decimal_corrections` | Comments only (>2 decimal places; comma-as-decimal) |
| 8 | Coherence | `sentence_coherence_corrections.apply_sentence_coherence_corrections` | Comments flagging sentences that fail to parse |
| 9 | Grammar | `grammar_corrections.apply_contingent_grammar_comments` | Comment-only agreement issues visible after earlier rewrites ("their work are") |
| 10 | Captions | `caption_apa7_check.apply_caption_apa7_comments` | Comments: captions needing split into APA 7 label/title/Note paragraphs |
| 11 | Table N notation | `table_n_notation_comments.apply_table_n_notation_comments` | Comments: bare capital "N" column headers |
| 12 | Table boundaries | `table_section_boundary_comments.apply_table_section_boundary_comments` | Comments: sections opening/closing directly with a table |
| 13 | Table keep-together | `table_keep_together.apply_table_keep_together` | Direct XML: cantSplit rows, repeat header row, keepNext caption |
| 14 | Table page breaks | `table_page_breaks.apply_table_page_breaks` | Oversized tables start on a fresh page (row/text estimate) |
| 15 | Appendices | `appendix_removal.apply_appendix_removal` | Comment: JUTLP doesn't accept appendices |
| 16 | Blinded citations | `blinded_citation_comments.apply_blinded_citation_comments` | Comments: "[Author] et al." placeholders from peer review |

### Stage G — Reference cluster (strictly ordered)

Ordered so styling passes operate on the **final** reconstructed reference text:

1. `reference_format_corrections.apply_reference_format_corrections` — APA 7 rewrites of whole entries as tracked del/ins (uses ref-check results; uses `reference_reconstructor.build_apa7_from_crossref`).
2. `_inject_crossref_doi_links` (pipeline helper) — CrossRef-verified DOI hyperlinks for entries lacking URLs.
3. Re-seed revision-id counter.
4. `reference_indent_corrections.apply_reference_indent_corrections` — APA hanging indent (tracked pPr change).
5. `run_font_corrections.apply_run_font_corrections` — normalise fonts to Arial 11 pt, including reconstructed/link runs.
6. `reference_order_comments.apply_reference_order_comments` — comment if list isn't alphabetical by surname.

### Stage H — Finalisation

- `short_paragraph_comments` — comments on <3-sentence paragraphs.
- `_insert_suspicious_ref_comments` — Word comments on unverified references.
- `_hyperlink_plain_urls_in_refs` — plain-text http(s) URLs become clickable hyperlinks.
- `_patch_settings_show_markup` — force "All Markup" balloon view in `settings.xml`.
- `_renumber_final_author_queries` — renumber visible "Author Query N" labels to match document anchor order.
- Result dict returned (report, ref results, LLM result, per-pass action lists, `stage_errors`).

### Stage I — Results & download (`app/main.py`)

The session flips to `done`; `/api/results` merges validator + LLM notes (with false-positive overrides downgraded fail→warn) + Sam's deduped issues into categories (Structure/Front Page/Style/References/Editorial). `/api/download` streams the finished `.docx`.

---

## 3. Service Inventory

### AI services (`app/services/ai/`)

| Service | Purpose |
|---|---|
| `llm_client.py` | Thin OpenAI wrapper: client factory, `call_llm` / `call_llm_json` with model/temp/token config and error handling |
| `prompt_builder.py` | Assembles system + user prompts: extracts front-page content, maps paragraphs to canonical sections, formats flagged results |
| `editorial_review_service.py` | Orchestrates the LLM editorial review: sends prompts, parses structured notes + structural false-positive verdicts |

### Validation / structure

| Service | Purpose |
|---|---|
| `jutlp_validator.py` | Deterministic JUTLP template validation (required sections, order, subsections) producing rule-ID'd results |
| `document_analysis_services.py` | Core document reading helpers: paragraph loading, word counting, Heading-1 section detection |
| `document_injestion_services.py` | `read_docx` loader returning a python-docx `Document` |
| `document_zones.py` | Classifies each paragraph into zones (front page / abstract / body / references / captions) used by many passes |
| `document_normalisation_services.py` | Phase-0 cleanup: accept author tracked changes, strip colour/highlight, delete guidance-note and blank paragraphs |
| `jutlp_articles.py` | Small rotating feed of published JUTLP articles shown in the web UI |

### References & citations

| Service | Purpose |
|---|---|
| `reference_checker.py` | Parses the reference list, queries CrossRef (with disk cache), returns verification/format results per entry |
| `reference_reconstructor.py` | Rebuilds an APA 7 reference string from a CrossRef record (`build_apa7_from_crossref`) |
| `reference_format_corrections.py` | Applies APA 7 reference-format rewrites as tracked changes using checker output |
| `reference_indent_corrections.py` | Adds APA hanging indent to every reference entry (tracked pPr change) |
| `reference_order_comments.py` | Comments when the reference list isn't alphabetised by first-author surname |
| `reference_type_checker.py` | Classifies reference types (journal, book, chapter, web…) for format decisions |
| `reference_hyperlink_colour_corrections.py` | Fixes hyperlink run colouring inside references |
| `citation_formatting_corrections.py` | In-text citation formatting fixes |
| `narrative_citation_corrections.py` | Fixes narrative citation forms ("Smith (2020) states…") |
| `et_al_corrections.py` | "et al." usage/punctuation corrections |
| `blinded_citation_comments.py` | Flags blinded/placeholder citations left over from peer review |
| `quotation_utils.py` | Shared quotation-mark handling helpers |

### Formatting & style

| Service | Purpose |
|---|---|
| `heading_corrections.py` | Tracked-change heading fixes: strip numbers, enforce canonical JUTLP section names/levels |
| `run_font_corrections.py` | Normalises run-level fonts (Arial 11 pt) across body and references |
| `document_styling_fixes.py` | Assorted style-level fixes |
| `body_format_corrections.py` | Body paragraph formatting fixes |
| `language_corrections.py` | Australian English spelling corrections as tracked changes (+ repeat summary helper) |
| `decimal_corrections.py` | Decimal precision / comma-as-decimal comments |
| `number_word_corrections.py` | Spells out whole numbers 0–9 in prose (tracked changes) |
| `abbreviation_corrections.py` | `e.g.`/`i.e.` comma fixes and `Fig.`→`Figure` house style |
| `caption_apa7_check.py` | Flags figure/table captions needing APA 7 three-paragraph split |
| `appendix_removal.py` | Comments advising removal/integration of appendix content |
| `timestamps.py` | Timestamp helpers for comments/output naming |

### Tables

| Service | Purpose |
|---|---|
| `table_keep_together.py` | Prevents tables splitting across pages (cantSplit/tblHeader/keepNext) |
| `table_page_breaks.py` | Starts oversized tables on a fresh page |
| `table_n_notation_comments.py` | Comments on ambiguous capital-N table headers |
| `table_section_boundary_comments.py` | Comments on sections opening/closing directly with a table |

### Grammar, spelling & language quality

| Service | Purpose |
|---|---|
| `spell_checker.py` | pyspellchecker-based typo detection: confident fixes → tracked changes, ambiguous → comments |
| `grammar_corrections.py` | LLM-assisted grammar fixes plus late contingent subject-verb-agreement comments |
| `sentence_coherence_corrections.py` | Flags sentences that fail to parse |
| `short_paragraph_comments.py` | Comments on under-developed (<3 sentence) paragraphs |

### Acronyms & abbreviations

| Service | Purpose |
|---|---|
| `acronym_store.py` | JSON-backed acronym allow-list CRUD (seeded from `app/data/acronyms.json`, path overridable) |
| `acronym_corrections.py` | Zone-aware acronym-introduction checks with consolidated comments and optional tracked-change expansions |

### Front page / content generation

| Service | Purpose |
|---|---|
| `output_generation_samfix.py` | "Sam's" front-page builder: title/author/abstract/keywords/citation/body check plans applied as tracked changes; also author-query renumbering |
| `body_llm_edits.py` | LLM-proposed find/replace body edits with token diffing, validation, dedup, and propagation (`build_body_edit_plan`) |
| `editorial_review_comments.py` | Converts editorial review plans into Word-comment plan items |
| `keywords_generation.py` | Keyword-list generation/validation for the front page |

### Output generation

| Service | Purpose |
|---|---|
| `output_generation.py` | Core commented-docx writer: anchors comments to paragraphs, reference issue summary, tracked-change plumbing |
| `output_filename.py` | Builds `FirstAuthor_JUTLP_Year_CopyEditN.docx` filenames from the author line |

---

## 4. Reusability Assessment for OpenEditor

OpenEditor's scope: manuscript uploads, **generic APA 7 formatting rules**, **CrossRef-based reference validation**, reviewed-document output. Assessment per major component:

### ✅ Reusable as-is

| Component | Notes |
|---|---|
| `main.py` skeleton (auth, sessions, threads, rate limiting, upload/download/cancel API) | Journal-agnostic already; just drop the JUTLP articles feed endpoint |
| `document_normalisation_services.py` | Pure OOXML hygiene, no journal logic |
| `document_zones.py` | Generic zone detection (abstract/body/references); only heading-name transitions need tweaking |
| `document_analysis_services.py`, `document_injestion_services.py` | Generic docx utilities |
| `reference_checker.py` (CrossRef querying + cache) | The CrossRef query/cache layer is exactly what OpenEditor needs; strip JUTLP-specific rule IDs |
| `reference_reconstructor.py` | `build_apa7_from_crossref` is literally APA 7 reconstruction — core asset for OpenEditor |
| `reference_indent_corrections.py` | APA hanging indent is journal-agnostic |
| `run_font_corrections.py` | Font normalisation (parameterise target font) |
| `spell_checker.py`, `language_corrections.py` | Generic spelling/AU-English machinery |
| `decimal_corrections.py`, `number_word_corrections.py`, `quotation_utils.py`, `timestamps.py` | Generic mechanics |
| Table cluster (`table_*`) | All generic Word layout behaviour |
| `output_generation.py` comment/tracked-change infrastructure | The hardest-to-build part of this codebase; reuse wholesale |
| `ai/llm_client.py` | Model-agnostic OpenAI wrapper |
| `acronym_store.py` + admin routes | Useful feature, no JUTLP coupling |
| Deployment scaffolding (Procfile pattern, rate limiting, ProxyFix) | Directly transferable |

### 🔧 Adaptable (reuse with modification)

| Component | Change needed for OpenEditor |
|---|---|
| `ai/editorial_review_service.py` + `prompt_builder.py` | Architecture reusable; prompts currently encode JUTLP canonical sections/house style — rewrite prompt content for generic APA 7 review |
| `body_llm_edits.py` | Edit-plan machinery solid; tune skip rules and prompt |
| `grammar_corrections.py`, `sentence_coherence_corrections.py` | Keep; adjust any JUTLP phrasing in generated comments |
| `heading_corrections.py` | Replace JUTLP canonical-section renaming table with your own (or disable renaming, keep number-stripping) |
| `caption_apa7_check.py` | Already APA 7 — mostly reusable; verify caption conventions match your rules |
| `reference_format_corrections.py` | Keep the tracked-rewrite engine; swap the rule set to OpenEditor's APA 7 profile |
| `reference_type_checker.py`, `reference_order_comments.py` | APA-generic logic; light adaptation |
| `output_filename.py` | Change naming scheme from `..._JUTLP_...` pattern |
| `citation_formatting_corrections.py`, `narrative_citation_corrections.py`, `et_al_corrections.py` | Rules largely APA 7; remove any JUTLP overrides |
| `short_paragraph_comments.py`, `blinded_citation_comments.py` | Generic heuristics; decide whether these fit OpenEditor's editorial policy |
| `acronym_corrections.py` | Logic generic; zone detection depends on `document_zones` tweaks |

### ❌ Rebuild / JUTLP-specific — **not portable**

| Component | Why |
|---|---|
| `jutlp_validator.py` | Encodes JUTLP required sections/order/subsections. Rebuild around your own rule set |
| `app/domain/*` (`canonical_jultp_template.py`, `jutlp_guidelines.py`, `JUTLP Template 2026.docx`, `jutlp_template_style_map.json`, `jutlp_editorial_examples.py`) | Entirely JUTLP knowledge base |
| `output_generation_samfix.py` ("Sam's pass") | Front-page rules (title/author/abstract/keywords format) are pure JUTLP house style; hard-coded revision-id ranges |
| `appendix_removal.py` | Rule exists because JUTLP forbids appendices |
| `keywords_generation.py` | JUTLP keyword conventions |
| `jutlp_articles.py` + `/api/jutlp-articles` | UI decoration specific to JUTLP |
| `abbreviation_corrections.py` (`Fig.`→`Figure` rule) | That specific rule is JUTLP house style; the e.g./i.e. part is generic |

**Summary:** roughly two-thirds of the codebase (docx manipulation, comment/tracked-change infrastructure, CrossRef layer, deployment scaffolding) transfers to OpenEditor. The JUTLP knowledge lives almost entirely in `app/domain/`, `jutlp_validator.py`, and `output_generation_samfix.py` — plan to replace those with OpenEditor's APA 7 rule set rather than porting them.

---

## 5. End-to-End Pipeline Flowchart

```mermaid
graph TD
    U[User uploads .docx] --> AUTH{Auth gate<br/>APP_PASSWORD}
    AUTH --> GUARD[Guards: .docx check,<br/>MAX_UPLOAD_MB, MAX_WORD_COUNT]
    GUARD --> SESS[(session_id registered<br/>background thread started)]
    SESS --> POLL[Client polls /api/results]

    subgraph P0["Phase 0 · Normalisation"]
        NORM[normalise_docx<br/>strip tracked changes, colour,<br/>guidance paragraphs]
    end

    SESS --> P0
    NORM --> PAR{Phase 1<br/>Parallel analysis}

    subgraph DET["Deterministic analysis"]
        VAL[jutlp_validator.validate<br/>template & structure rules]
        REF[reference_checker.check_and_report<br/>parse refs · query CrossRef API<br/>· cached verification]
    end

    PAR --> VAL
    PAR --> REF

    subgraph AI["AI Services"]
        PB[prompt_builder<br/>system + user prompts] --> LLM[OpenAI call_llm_json<br/>editorial review notes<br/>false-positive verdicts]
    end

    VAL --> ERS[run_editorial_review]
    REF --> ERS
    ERS --> PB

    subgraph ASM["Phase 3 · Assembly"]
        GEN[generate_commented_docx<br/>validator + ref + LLM comments]
        SAM[build_edited_document<br/>front-page tracked changes]
        DEDUP[duplicate comment removal<br/>+ normalisation summary]
    end

    LLM --> GEN
    VAL --> GEN
    REF --> GEN
    GEN --> SAM
    SAM --> DEDUP

    subgraph CORR["Sequential correction passes<br/>shared tracked-change ID counter"]
        direction TB
        H[headings] --> SP[AU spelling] --> NW[number-word] --> AB[abbreviations]
        AB --> SC[spell check] --> AC[acronyms] --> DC[decimals]
        DC --> CO[sentence coherence] --> GR[contingent grammar] --> CAP[caption APA 7]
        CAP --> TN[table N notation] --> TS[table boundaries] --> TK[table keep-together]
        TK --> TP[table page breaks] --> APX[appendix comment] --> BL[blinded citations]
    end

    DEDUP --> CORR

    subgraph REFS["Reference cluster · ordered"]
        direction TB
        RF[APA 7 format rewrites<br/>tracked changes] --> DOI[CrossRef DOI hyperlinks]
        DOI --> RI[hanging indent] --> FN[font normalisation Arial 11]
        FN --> RO[alphabetical-order check]
    end

    CORR --> REFS

    subgraph FIN["Finalisation"]
        SPC[short-paragraph comments] --> SRC[suspicious-ref comments]
        SRC --> HL[URL hyperlinking] --> MV[force All Markup view]
        MV --> RQ[author-query renumbering]
    end

    REFS --> FIN

    FIN --> DONE[(session done ·<br/>results merged into categories)]
    DONE --> DL[/api/download<br/>reviewed .docx with<br/>comments + tracked changes/]

    style AI fill:#e8f0fe,stroke:#4a86e8
    style REFS fill:#e6f4ea,stroke:#34a853
    style CORR fill:#fef7e0,stroke:#f9ab00
```

---

*This artifact was generated via OpenCode. Maintained for the OpenEditor team. Generated from source inspection of `app/main.py` and `app/pipelines/feedback_gen_pipeline.py`.*
