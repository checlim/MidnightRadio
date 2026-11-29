<p align="center">
  <img src="docs/images/midnight-radio-banner.png" alt="Midnight Radio: an open book releasing glowing scenes of a castle, a figure in a fedora and a sailing ship into a vintage walnut valve radio, beneath a Gothic window and a full moon" width="100%">
</p>

<h3 align="center">Turn DRM-free EPUBs into golden-age radio dramas, played on a vintage valve radio.</h3>

<p align="center"><em>Kiroween 2026 · Resurrection category</em></p>

---

Midnight Radio brings back the 1930s–1950s radio play. Give it a DRM-free EPUB and each chapter becomes an episode: an announcer cold open, a consistent cast of character voices, condensed narration, sound effects, scene ambience, musical stings and a "tune in next time" cliffhanger. You listen through a skeuomorphic valve radio: flip the power switch, and turn the dial to change chapters.

Two promises guide the design:

- **Every character keeps one voice for the whole book.**
- **The story is told faithfully.** Dialogue is quoted verbatim and nothing is invented. The pipeline is designed so that every script must pass an automated dialogue-fidelity check before any audio is generated.

The live demo plays pre-rendered public-domain Gothic fiction (*Dracula*), so listeners can tune in without triggering any generation. New episodes are made in the studio, which on the live site needs the judge passkey.

> **Status:** the whole flow works end to end: upload an EPUB, cast it with a designed voice per character, adapt each chapter, add sound design, render speech, mix and master, and play it on the valve radio. *Dracula* Chapters I and II are live at <https://midnightradio.duckdns.org>. See [`tasks.md`](.kiro/specs/midnight-radio/tasks.md) for progress.

## How it works
```
EPUB ─▶ Ingest ─▶ Cast + voices ─▶ Sound library ─▶ Adapt ─▶ Validate ─┬─▶ Render (TTS cache) ─▶ Mix + master ─▶ Verify ─▶ Episode
                                                      ▲          │
                                                      └─ retry ◀─┘ (≤2, with the problems found)
```
| Stage | What happens |
|---|---|
| **Ingest** | Safely unpack the EPUB, strip front matter and footnotes, extract an inventory of source quotes, and split chapters over 8,000 words. |
| **Cast + voices** | An LLM reads the whole book for its characters, once. It writes a short voice description for every speaking character, Qwen3-TTS VoiceDesign turns each into a reference clip, and every character keeps that voice for the whole book. The Announcer and Narrator keep the series voices. |
| **Sound library** | With sound design on, the job first makes sure a ready sound library exists. Foley is generated on a sound-effect server, the best take of each cue is chosen automatically, and CC0 music is added. Each build is a versioned snapshot, and a job keeps the one it started with. |
| **Adapt** | An LLM writes a scene-structured radio script as validated JSON, using only the sounds in that library. An episode already written can have sounds added instead, without changing a word of speech (enforced in code). |
| **Validate** | Check the schema, cast and sound IDs, then score dialogue fidelity (matched source quotes ÷ total). Scripts below 0.90 are retried, then failed, so they never reach TTS. |
| **Render** | Clone each line's voice with Qwen3-TTS from its reference clip, on a remote GPU or this machine. Output goes into a content-addressed WAV cache with atomic writes, so unchanged lines are never rendered twice. Long lines are rendered in parts and joined. |
| **Mix + master** | Use ffmpeg to assemble scenes, duck ambience under speech, derive a Vintage AM variant, and master both to −16 LUFS. Output is MP3 with WebVTT captions. |
| **Verify** | Before an episode goes on air, both MP3s must decode completely, match the timeline's length, and meet the loudness and true-peak targets, with a caption for every line. Each episode is a new revision with a report of every sound it uses (hash, licence, source), and the previous one stays on air until it passes. |
<p align="center">
  <img src="docs/images/architecture.svg" alt="Architecture: the browser reaches nginx over HTTPS, which proxies to the Next.js web app on one server. The web app and the worker run under systemd and share one data folder (SQLite with the job queue, uploads, voices, the render cache, the sound library and published episodes). The worker runs the pipeline and calls the LLM API, the Qwen3-TTS speech server and the sound-effect server, each on any host that implements its API. Development uses Kiro specs, steering, a hook, the sfx-library MCP server, the script-auditor agent and tests." width="100%">
</p>

Full details are in [`design.md`](.kiro/specs/midnight-radio/design.md).
## Repository layout
```
apps/
  web/              Next.js valve-radio player, the studio (upload, chapters, progress, cast) and its API routes; serves published episodes at /broadcast/
  worker/           Job queue (leases, heartbeats, crash recovery, cancellation), the episode and sound-design jobs, the pipeline, the sound-library stage, and pnpm generate
packages/
  core/             Script schema (Zod) and JSON Schema generator, quote parser, text normaliser, validators, casting rules, sound and sound-design rules
  db/               SQLite migrations, the spend ledger, Cast, Scripts and their revisions, job progress, the sound library's takes and snapshots, episode revisions
  ingest/           Safe EPUB reading, chapter text, scene breaks and the 8,000-word splitter
  llm/              Casting, voice descriptions, adaptation with repair and the sound-design pass, behind a provider-agnostic interface
  tts/              TtsProvider interface, strict WAV validation, the atomic render cache, the Qwen3-TTS and voice-design clients, the sound-effect client, an offline StubProvider
  mix/              ffmpeg wrapper, timeline, ducking, AM filter, mastering, episode verification, and sound-library assembly (take choice, music import)
services/
  local-audio/      Speech servers (docs/tts-service-api.md): the local Qwen3-TTS host (Apple Silicon) with the sound-effect reference server, and kaggle/ (Qwen3-TTS on a cloud GPU behind an https tunnel); never deployed
mcp/
  sfx-library/      MCP server (stdio) over the sound library: search, details, music cues, Script sound audit
assets/
  voices/           Series voices (Announcer, Narrator) and the pinned voice-clone and voice-design builds
  sfx/              Sound-effect prompts, CC0 music and its sources: the committed inputs to the sound library
fixtures/
  books/            Public-domain Standard Ebooks EPUBs, checksum-pinned, with demo selections (manifest.json)
docs/               The speech and sound-effect service APIs
scripts/studio.ts   pnpm studio: the web app and the worker together
.kiro/
  specs/            Requirements, design and task plan
  steering/         Product, tech and radio-script style guides for Kiro
  agents/           The script-auditor custom agent
  hooks/            Agent hooks
  settings/         MCP registration
```
## Getting started

**Requirements:** Node 24, pnpm 10.18 (via Corepack), Git, and ffmpeg with ffprobe (`brew install ffmpeg` on macOS; developed with 9.0.2). Tests that run ffmpeg are skipped without it; `REQUIRE_FFMPEG=1` makes a missing ffmpeg a failure. Generating episodes (not needed for development or tests) will also need Python and a machine that can run the local audio models: an NVIDIA GPU or Apple Silicon.

```sh
corepack enable
pnpm install
pnpm typecheck
pnpm test
```

Run the worker locally (it creates and migrates the database in `DATA_DIR`, then waits for jobs; stop it with Ctrl+C):

```sh
DATA_DIR=./data pnpm -C apps/worker start
```

Run the studio (web app and worker together, generation on) and open <http://localhost:3000/studio>. `--stub` uses an offline stand-in model and tone voices, so it needs no key and no audio models; `--prod` serves the production build (use it on a server):
```sh
pnpm studio --stub
```
Make episodes from the command line instead (`--list` shows the chapters):
```sh
pnpm generate fixtures/books/bram-stoker_dracula.epub --chapters 1
```
Regenerate the Script JSON Schema after editing `packages/core/src/schema.ts` (the Kiro hook below does this on save):

```sh
pnpm -C packages/core schema:generate
```

## Configuration

Copy `.env.example` to `.env`. Secrets are read only from environment variables and are never logged.

| Variable | Purpose |
|---|---|
| `DATA_DIR` | Persistent directory for the SQLite database (default `/data`). |
| `WORKER_SHUTDOWN_TIMEOUT_MS` | How long the worker waits on SIGTERM to release its current job before exiting (default 4,000, below Fly.io's 5 s and Docker's 10 s kill timeouts). |
| `LLM_API_KEY`, `LLM_MODEL` | Credentials and model for casting and adaptation. Any OpenAI-compatible Chat Completions endpoint with JSON-schema output works. Without a key, no paid LLM call is possible. |
| `LLM_BASE_URL`, `LLM_TIMEOUT_MS` | Endpoint (default `https://api.openai.com/v1`) and per-request timeout (default 90,000 ms). |
| `LOCAL_AUDIO_URL`, `LOCAL_AUDIO_TOKEN` | The speech server (default `http://127.0.0.1:8765`): plain http only on loopback, otherwise https with a token of at least 16 characters, e.g. the Kaggle server's tunnel (`services/local-audio/kaggle/README.md`). |
| `LOCAL_AUDIO_TIMEOUT_MS`, `LOCAL_AUDIO_MS_PER_CHAR`, `TTS_SEED` | Per-render timeout (default 10 minutes), the assumed render time per character for the pre-render estimate (default 118 ms, measured on an Apple M2 with the 1.7B model; set your own machine's value), and the seed sent with every render. |
| `GLOBAL_DAILY_TTS_CHAR_LIMIT` | TTS characters allowed per UTC day. TTS runs locally, so this limits render time rather than spend. Missing or `0` disables TTS. |
| `GLOBAL_DAILY_LLM_TOKEN_LIMIT` | LLM tokens (input plus capped output) allowed per UTC day. Missing or `0` disables paid LLM calls. |
| `BOOK_TTS_CHAR_LIMIT` | Operator ceiling on any one book's TTS budget (default 60,000). A user-chosen budget can't exceed it. |
| `SFX_SERVICE_URL`, `SFX_SERVICE_TOKEN`, `SFX_SERVICE_TIMEOUT_MS` | The sound-effect server ([API](docs/sfx-service-api.md)) used to build the shared sound library for jobs with sound design, and by `pnpm sfx:build`. Same https/token rules as speech. Unset: sound-designed jobs use the library already built in `<DATA_DIR>/sfx-library`, or fail saying what to set. |
| `GENERATION_ENABLED` | Off by default: the studio and every generation route are disabled, and only published episodes play. `pnpm studio` turns it on; the live site runs with it on, behind `UPLOAD_PASSKEY`. |
| `MIDNIGHT_STUB_PROVIDERS` | `true` swaps in the offline stand-in model and tone voices (what `pnpm studio --stub` and the tests use). Not fit to be heard as a drama. |
| `CLIENT_IP_HEADER` | The header your proxy sets to the client's address (e.g. `x-real-ip` behind nginx), so each client gets its own rate limit and passkey lockout. Never `x-forwarded-for`. Unset: every client shares one. |
| `UPLOAD_PASSKEY` | Optional judge passkey for all custom generation, sent in the `x-midnight-passkey` header. Demo playback stays public. |

Every LLM call and TTS render goes through the spend ledger (`packages/db/src/budget.ts`):

- **Reserving:** before the provider is contacted, the call reserves its expected cost in SQLite. Calls that would exceed a cap are rejected, and the job is parked as `over_budget`.
- **Settling:** usage the provider doesn't report is recorded as the full reserved amount. Usage above the reservation is recorded and counts toward the cap, so later calls are refused.
- **Estimates:** LLM input tokens are an estimate, so a single call can go over by its estimation error.

## Deployment
The live site is one server running the app from a git checkout, with no container: systemd runs `pnpm studio --prod`, and nginx terminates HTTPS (a Let's Encrypt certificate) and proxies to it. `pnpm studio --prod` builds the web app once, then runs the web app and the worker as two processes with the same absolute `DATA_DIR`. If either stops, it stops the other, and on SIGTERM it stops both, so systemd sees one service.
- **Server:** Node 24, pnpm (via Corepack), git and ffmpeg with ffprobe (the live server has FFmpeg 4.4.2; `packages/mix/src/test-support/run-ffmpeg44.sh` runs the mix tests against that version). No audio model runs here: speech and voice design go to `LOCAL_AUDIO_URL` (the Kaggle server) and sound effects to `SFX_SERVICE_URL`, both over https with a token.
- **`.env`** in the checkout: `LLM_API_KEY` and `LLM_MODEL`, `LOCAL_AUDIO_URL`/`LOCAL_AUDIO_TOKEN`, `SFX_SERVICE_URL`/`SFX_SERVICE_TOKEN`, the daily caps, `DATA_DIR`, a long random `UPLOAD_PASSKEY` (`openssl rand -hex 24`), and `CLIENT_IP_HEADER` (below). Keep `music-candidates/` on the server.
- **systemd:** a service whose working directory is the checkout, running `pnpm studio --prod`, restarted on failure and started at boot. For example:
  ```ini
  [Service]
  WorkingDirectory=/path/to/MidnightRadio
  ExecStart=/usr/bin/env pnpm studio --prod
  Restart=on-failure
  [Install]
  WantedBy=multi-user.target
  ```
- **nginx:** proxy the site to `http://127.0.0.1:3000` and redirect plain http to https. Allow EPUB uploads with `client_max_body_size 20m;`. Pass the client's address in a header the client cannot forge, `proxy_set_header X-Real-IP $remote_addr;`, and set `CLIENT_IP_HEADER=x-real-ip`. Without it, every visitor shares one rate limit and one passkey lockout, so a few wrong guesses from anyone lock out everyone. Keep port 3000 closed to the outside, so nobody can reach the app without nginx and send a forged header.
- **Data:** everything the site needs lives in `DATA_DIR`: the SQLite database, uploads, each book's voices, the render cache, the sound library and the published episodes (`broadcast/`, served at `/broadcast/`). Back up that folder.
- **Update:** `git pull`, `pnpm install`, then restart the service. Database migrations run on start, and published episodes stay in `DATA_DIR`.
## Testing
```sh
REQUIRE_PYTHON_CONTRACT=1 REQUIRE_FFMPEG=1 pnpm test                     # every package
pnpm --filter @midnight-radio/web build && pnpm --filter @midnight-radio/web e2e   # browser tests
packages/mix/src/test-support/run-ffmpeg44.sh                             # mix tests on FFmpeg 4.4.2 (Docker)
```
Tests use [Vitest](https://vitest.dev), [`fast-check`](https://fast-check.dev) property-based tests and [Playwright](https://playwright.dev). They never call paid APIs: they use an offline stand-in model, the `StubProvider` tone voices and a fake sound-effect server. There is no CI pipeline. Property suites cover, among others:
- **Text:** the normaliser is idempotent and never deletes words, case or punctuation; ingestion keeps inline words together; the splitter keeps every token within its bounds; quote parsing.
- **Faithfulness:** a Script that says every quote, however split, matches them all; verbatim quotation; the 35-word narration rule; a sound-design pass never changes speech, music or pauses.
- **Casting:** voice assignment is independent of input order, gives speakers distinct voices and never a reserved one.
- **Audio:** WAV validation and encoding, cache keys, the mix timeline's ordering and gaps, long-line splitting that joins back exactly.
- **Safety:** lease fencing under random interleavings of workers, budget caps under random sequences, the rate limiter, passkey comparison.

Concurrency tests use real processes: several workers claiming from one queue, several processes reserving against one cap, several processes opening a fresh database at once, and render processes killed with SIGKILL before and after the cache publishes a file. Acceptance tests run the sound-design workflow through the real queue, database and ffmpeg: library before adaptation, a remix with zero TTS calls, a failed remix keeping the previous episode, cancellation and resume, and legacy jobs unchanged.
## Built with Kiro

This project is developed spec-first in [Kiro](https://kiro.dev):

- **Specs:** EARS-format [requirements](.kiro/specs/midnight-radio/requirements.md), a [design](.kiro/specs/midnight-radio/design.md), and a [task plan](.kiro/specs/midnight-radio/tasks.md) traced to requirement IDs.
- **Steering:** [`product.md`](.kiro/steering/product.md) and [`tech.md`](.kiro/steering/tech.md) are always included. [`radio-voice.md`](.kiro/steering/radio-voice.md), the 1940s radio-script style guide, applies to `packages/llm/**`.

- **MCP server:** `mcp/sfx-library` serves four read-only tools over `assets/sfx/index.json`: `search_sfx`, `get_sfx`, `list_music_cues` and `audit_script_sfx`. The audit uses the same checks as the pipeline (`packages/core/src/sfx.ts`). Start it with `node mcp/sfx-library/bin/sfx-library.mjs`; register it in `.kiro/settings/mcp.json` to use it in Kiro.
- **Custom agent:** [`script-auditor`](.kiro/agents/script-auditor.md) checks a Script's sounds with those tools and suggests valid replacements. It is read-only and brings its own copy of the server.
- **Property-based tests:** `fast-check` suites written from the spec's properties (see Testing).
- **Hook:** [`schema-regenerate-on-save`](.kiro/hooks/schema-regenerate-on-save.json) regenerates the Script JSON Schema and runs the core tests when `packages/core/src/schema.ts` is saved.
- The MCP tools and the `script-auditor` agent have been run from Kiro; what they reported is recorded in task 12.4 of [`tasks.md`](.kiro/specs/midnight-radio/tasks.md).

## Content and rights

- Demo content is public-domain fiction only.
- Midnight Radio does not circumvent DRM and does not clone real people's voices.
- Generated episodes are AI-produced and will be labelled as such in the player.
- Character voices are designed from written descriptions with Qwen3-TTS VoiceDesign, never copied from a real person.
- Sound effects and music will be CC0 or project-created (some foley generated offline through the [sound-effect service API](docs/sfx-service-api.md), with a model of the operator's choosing, such as MOSS-SoundEffect v2.0), with each asset's source and licence listed in `ATTRIBUTION.md`.

## License

The source code is released under the [MIT License](LICENSE).

Bundled books, sound effects and music are not covered by that licence. They keep their own terms, which will be listed in `ATTRIBUTION.md`. The books are public-domain texts, and the Standard Ebooks editions' markup is dedicated to the public domain under CC0.
