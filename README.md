# Wortgarten

An offline-first German vocabulary and grammar trainer (PWA) for Turkish speakers — storing cards and progress locally in IndexedDB, with optional Supabase sync, Web Push reminders, and a test-enforced content pipeline.

**Live demo:** [wortgarten-beta.vercel.app](https://wortgarten-beta.vercel.app) — works immediately without an account (German interface with optional Turkish hints).

## Screenshots

| Daily Hub (`Heute`) | Active Study Card |
| --- | --- |
| ![Wortgarten daily hub with spaced-repetition counters and quick-add](docs/screenshots/01-home.png) | ![Active vocabulary card with plain-German definition, Turkish hint toggle, and Tatoeba example](docs/screenshots/02-daily-session.png) |

**Word Lookup (inflections, collocations & examples):**

![Word lookup modal showing frequency, verb principal parts, collocations, and example sentence](docs/screenshots/03-word-lookup.png)

## Features

- **Daily 20-minute SRS session:** Mixes new, due, and difficult words with spaced repetition (`lib/review-scheduler.ts`).
- **Word lookup:** Bundled WikDict German–Turkish dictionary, Wiktionary inflection tables, verb government (*Rektion*), frequency indicators, and licensed visuals (`app/api/lookup`).
- **Grammar practice:** Reference tables, fill-in-the-table recall, article/case/inflection drills, and a structured rule library.
- **Examples & collocations:** Every word includes at least one usage pattern with a Turkish gloss; examples come from the bundled lexicon, study cards and Tatoeba; Tatoeba examples are attributed.
- **Plain-German definitions:** Card explanations are restricted to a curated A1–A2 defining vocabulary (`lib/defining-vocabulary.txt`), enforced by automated tests.
- **Themed word packs & custom import:** ~1,970 bundled entries (A1–B1 core vocabulary, frequency lists, workplace, shopping, adverbs) plus JSON import (`docs/import-format.md`).
- **Offline-first PWA:** Installable web app with a service worker caching the app shell, build assets, and images (`public/sw.js`).
- **Optional cross-device sync:** Email login via Supabase syncs local IndexedDB state across devices without requiring an account to use the app.
- **Web Push reminders (VAPID):** the dispatcher checks hourly and sends at most one reminder per device per local day when review is due.
- **Speaking practice:** Microphone recording for exam-style and pattern drills.

## Architecture

```mermaid
flowchart TB
    subgraph Client["Browser PWA (Offline-First)"]
        UI["React 19 UI (App Router)"]
        Logic["Learning Engine (SRS, Grammar, Packs)"]
        IDB[("IndexedDB (Source of Truth)")]
        SW["Service Worker (Shell & Asset Cache)"]
        UI --> Logic --> IDB
        UI -.-> SW
    end

    subgraph Server["Next.js 16 Route Handlers (Vercel)"]
        Lookup["/api/lookup, /api/examples, /api/word-inflections (Local-first, Rate-limited)"]
        PushAPI["/api/push/* (Settings & Dispatch)"]
        AI["/api/ai/* (Optional PKCE Sentence Check)"]
    end

    subgraph Data["Supabase (Postgres + Auth)"]
        SyncDB[("wortgarten_sync_items (RLS + SECURITY DEFINER Commit RPC)")]
        PushDB[("wortgarten_push (Secret-Gated RPC, No Service Role Key)")]
    end

    GHA["GitHub Actions (CI + Hourly Push Dispatch)"]

    UI --> Lookup
    UI --> PushAPI
    UI -.-> AI
    Logic -.->|"Optional Sync"| SyncDB
    PushAPI --> PushDB
    GHA -->|"Cron Secret"| PushAPI
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full details on sync conflict handling, database policies, and HTTP security headers.

## Engineering Highlights

- **Local-first by design:** Core study sessions work offline after the first load and need no account; live dictionary and example lookups need internet access. Sync batches local mutations and merges remote changes using optimistic versioning.
- **Audited database boundary:** `wortgarten_sync_items` enforces Row Level Security. Authenticated users have direct `SELECT` access, but RLS limits verified users to their own rows; all writes go through a `SECURITY DEFINER` RPC (`search_path = ''`) that derives ownership from `auth.uid()`, validates payload keys/sizes, and rejects stale writes.
- **No service-role key in application code:** Push subscriptions live in a separate schema accessible only via an RPC gated by a hash of a server-only 64-hex secret.
- **Hardened outbound requests:** Push endpoints are validated against an allowlist of known push hosts with redirects disabled; lookup routes only query fixed upstream hosts with encoded parameters; cron dispatch verifies its secret in constant time.
- **Token-safe optional AI check:** "Sign in with ChatGPT" uses PKCE (S256) with server-side code exchange and stores the rotating refresh token in an AES-GCM sealed `HttpOnly` cookie. It remains disabled unless explicitly configured. Alternatively, a user can paste their own OpenAI API key: it is stored only in that browser's `localStorage` and sent directly to `api.openai.com`, never to the Wortgarten server (`lib/ai-direct.ts`, `components/ai-check.tsx`). Use a restricted key and remove it on shared devices.
- **Content treated as code:** Automated tests verify linguistic invariants (e.g., every word has a usage pattern and definitions stay within the defining vocabulary), backed by static checks in `npm run audit:app`.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend & Routing | Next.js 16 (App Router), React 19, TypeScript 5.9, Tailwind CSS 4, Lucide Icons |
| Local Storage & Offline | IndexedDB (`fake-indexeddb` in tests), custom Service Worker (`public/sw.js`) |
| Backend & Sync (Optional) | Next.js Route Handlers, Supabase (Postgres, Auth, RLS, `SECURITY DEFINER` RPCs) |
| Notifications | Web Push with VAPID (`@block65/webcrypto-web-push`) |
| Testing & Quality | Node.js built-in test runner (`node:test`), `esbuild`, ESLint 9, TypeScript `tsc`, custom audit scripts |
| CI & Hosting | GitHub Actions (Node 22), Vercel |

## Getting Started

Requires **Node.js 22**.

```bash
npm ci
cp .env.example .env.local   # optional — the app runs local-first without it
npm run dev                  # http://localhost:3000
```

### Running Tests & Checks

```bash
npm test            # runs node --test tests/*.test.mjs
npm run typecheck   # tsc --noEmit
npm run lint        # eslint .
npm run build       # next build
npm run audit:app   # static checks for linguistics, SRS flows, sync/API, and CSS
```

**Verified test suite:** `515` tests across `90` `node:test` files (`514` passing, `0` failing, `1` skipped because it requires a private card export not included in this public repository).

### Environment Variables

All environment variables are optional. Without them, Wortgarten runs local-first without an account, and sync, push reminders and ChatGPT sign-in stay disabled. Learners can still check sentences with their own OpenAI API key in the browser.

| Variable | Purpose |
| --- | --- |
| `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` | Optional account sync and push subscription store |
| `WORTGARTEN_PUSH_STORE_SECRET` | Gate for the push store RPC (64 hex characters) |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | Web Push signing |
| `WORTGARTEN_PUSH_CRON_SECRET` / `CRON_SECRET` | Authorizes `/api/push/dispatch` |
| `OPENAI_SIWC_CLIENT_ID`, `SIWC_SESSION_SECRET` | Enables optional AI sentence check (SIWC client IDs are limited-access) |
| `OPENAI_SIWC_CLIENT_SECRET`, `SIWC_REDIRECT_URI`, `OPENAI_SIWC_MODEL` | Optional SIWC configuration |

The hourly push workflow (`.github/workflows/push-dispatch.yml`) uses repository variable `WORTGARTEN_URL` and secret `WORTGARTEN_PUSH_CRON_SECRET`; if unset, the job skips cleanly.

### Database Migrations

Supabase SQL migrations live in `supabase/migrations/` and can be applied in order via the Supabase CLI or SQL editor. To test sync, enable email/password sign-up and add your app URL with a trailing `/` to the allowed Auth redirect URLs. For confirmation emails, use a project-team address with Supabase's default mailer or configure custom SMTP.

## Project Structure

- `app/` — Next.js App Router pages, styles, and API route handlers
- `components/` — React UI components (study sessions, grammar drills, word lookup, sync/push settings)
- `lib/` — Learning engine, SRS scheduler, dictionary, sync coordinator, push transport, and reviewed JSON content
- `public/vocabulary-art/` — Licensed vocabulary images and visual attributions (`public/visual-sources.html`)
- `scripts/` — Content/image generation tooling and `scripts/audit/` static checks
- `tests/` — `node:test` suites (`90` files)
- `supabase/migrations/` — Postgres schema, RLS policies, and RPC definitions

## Built with AI coding tools — my role

Wortgarten was built with AI coding tools (**Claude Code** and **OpenAI Codex**); they wrote most of the code. My part:

- **Product & learning design:** Defined the learning workflow, the repetition rules, the plain-German (A1–A2) wording rule and the German–Turkish learner UX.
- **Requirements & priorities:** Decided which features and safeguards to build and in what order, and asked for the security checks described above.
- **Content checks:** Reported missing example sentences and audio, and checked corrections and attributions.
- **Testing:** Used the app daily, tested it by hand, reported bugs and checked the fixes.

## License

The **source code** is licensed under the **MIT License** — see [LICENSE](LICENSE).

Bundled third-party **learning content and media** retain their respective licenses:

| Content | Source | License |
| --- | --- | --- |
| Example sentences | Tatoeba contributors | CC BY 2.0 FR |
| German–Turkish dictionary | WikDict / FreeDict | CC BY-SA 3.0 (`public/dictionaries/LICENSE.txt`) |
| Inflections & patterns | Wiktionary | CC BY-SA 4.0 |
| Frequency list | Buchmeier | CC BY-SA 4.0 |
| Photos | Wikimedia Commons (per-file author & license) | Various CC licenses (`lib/wiki-photos.json`, `lib/reviewed-photos.json`) |
| Emoji | OpenMoji 17.0.0 / Twemoji 17.0.3 | CC BY-SA 4.0 / CC BY 4.0 |
| Icons | Lucide | ISC (Feather parts MIT) |
| Teaching illustrations | Original to this project | CC BY 4.0 |

Full per-asset attributions are listed in `public/visual-sources.html`.

## Status

Personal project, live as a public beta at [wortgarten-beta.vercel.app](https://wortgarten-beta.vercel.app). The optional AI sentence check supports either a user-supplied OpenAI API key in the browser or ChatGPT sign-in. ChatGPT sign-in requires `OPENAI_SIWC_CLIENT_ID` and a `SIWC_SESSION_SECRET` of at least 32 characters.
