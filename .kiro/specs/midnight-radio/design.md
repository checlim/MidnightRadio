# Design Document — Midnight Radio

## Overview

A single TypeScript monorepo: a Next.js web app (vintage valve-radio player + upload), a Node worker that runs the resumable pipeline, and an MCP server exposing the curated CC0 sound library to Kiro and custom agents during development. All audio models run locally: Qwen3-TTS for speech and MOSS-SoundEffect v2.0 for offline foley, behind a small local audio service. Generation happens on a local machine; the live deployment only plays pre-rendered demos. Audio assembly uses `ffmpeg`. State lives in SQLite on a persistent volume (`/data`); rendered audio and pre-rendered Gothic demo episodes live on local persistent disk (S3-compatible storage optional).

```
EPUB ─▶ Ingest ─▶ Cast ─▶ Adapt ─▶ Validate ─┬─▶ Render (TTS, atomic cache) ─▶ Mix (ffmpeg) ─▶ Episode MP3 + VTT
                                   ▲          │
                                   └─ retry ◀─┘ (≤2, with error + missing-quote feedback)
```

## Architecture & Deployment Topology

| Component | Responsibility | Tech |
|---|---|---|
| `apps/web` | Upload, cast editor, vintage valve-radio player | Next.js (App Router), Web Audio API |
| `apps/worker` | Resumable job runner for the pipeline | Node 24, SQLite-backed job queue |
| `packages/core` | Domain types, Script schema, quote extractor, validators | TypeScript, Zod, `fast-check` (PBT) |
| `packages/db` | SQLite migrations, connection setup, spend ledger (shared by web and worker) | `node:sqlite` (built into Node 24; experimental, prints a warning) |
| `packages/ingest` | EPUB → canonical chapters (inline-safe XHTML + quote norm) | `yauzl` (central-directory sizes checked before inflating; inflation capped at declared size) + `htmlparser2` (no external fetches) |
| `packages/llm` | Casting and single-pass structured JSON adaptation | OpenAI-compatible client (provider-agnostic) |
| `packages/tts` | `TtsProvider` interface, atomic render cache + providers | `QwenTtsProvider` (calls any server implementing the speech service API, `docs/tts-service-api.md`) + `StubProvider` |
| `services/local-audio` | Model hosts: the local service (Qwen3-TTS through an MLX port on Apple Silicon; reference server for the sound-effect service API, `/sfx`; the offline foley and voice-catalogue tools) and `kaggle/qwen_tts_server.py`, a self-contained speech server for a cloud GPU (official `qwen-tts`, CUDA) behind an https tunnel | Python; the local service is bound to `127.0.0.1`; the Kaggle server listens on loopback behind a tunnel and requires a token. Never part of the deployed app |
| `packages/mix` | Scene assembly, sidechain ducking, AM filter, loudness | `ffmpeg` via single logged wrapper |
| `mcp/sfx-library` | Curate/search/audit CC0 sound assets inside Kiro & tests | MCP server (stdio) |

### Live Judge URL Deployment

The deployment is **one server, no container**: a git checkout running `pnpm studio --prod`, which builds the web app once and runs Node 24 `apps/web` and `apps/worker` as two processes with `ffmpeg` on the host (FFmpeg 4.4.2 on the live server). Both get the same absolute `DATA_DIR`, where SQLite, job state, the render cache, uploads, voices, the sound library and the published episodes (`<DATA_DIR>/broadcast/`, served at `/broadcast/`) all live; migrations run on start. If either process stops, the script stops the other. Updating is `git pull`, `pnpm install` and a restart. systemd keeps it running (restarted on failure, started at boot), nginx terminates HTTPS with a Let's Encrypt certificate, and `DATA_DIR` is backed up (the README's Deployment section). This avoids a stateless/serverless worker, without claiming other deployments are impossible.

The live deployment runs with generation enabled behind the judge passkey (`UPLOAD_PASSKEY`) and the per-client rate limit: `pnpm studio --prod` sets `GENERATION_ENABLED=true`. The server holds the LLM key; speech and voice design run on a remote GPU (the Kaggle server) and foley on the sound-effect server, both over https with a token, so no audio model runs on the web server. Episodes are made there and published in place. Without generation (`GENERATION_ENABLED` unset or `false`, the default) upload and every generation route are hidden in the UI and refused server-side, and only published episodes play; the live site stays passkey-gated after judging (the user's decision, task 12.3).

Demo episodes are produced on the server and kept in `DATA_DIR`; nothing is generated **or paid for on boot**. Ship at least two stations (a short Gothic work or labelled contiguous excerpt plus *Dracula* Ch. 1). Choose a separate source-supported dialogue passage for multi-voice demonstrations; Poe's openings and *Dracula* Ch. 1 are not automatically dialogue-rich. Playback begins only after a user gesture; target first sound within 5 seconds on a documented test connection, not an unconditional page-load autoplay promise.

## Data Model (SQLite)

Implemented in `packages/db/src/migrations.ts` (append-only, versioned with `PRAGMA user_version`). Timestamps are Unix epoch milliseconds.

- `books(id, title, author, source_hash, char_budget, status, is_demo, created_at, voice_catalogue_id, voice_catalogue_hash)` — the catalogue pin is set when the Cast is saved; a Book with a pin has a frozen Cast.
- `chapters(id, book_id, idx, title, part, part_count, source_text, canonical_text, quote_spans_json, quote_parse_status, quote_diagnostics_json, quote_parser_version, normaliser_version, word_count, status)` — parts of a split chapter share `idx`; `(book_id, idx, part)` is unique. `quote_parse_status` is `pending`/`ok`/`ambiguous` (ambiguous fails closed).
- `cast_members(id, book_id, name, aliases_json, role, gender_hint, age_band, voice_id, description, added_in_chapter, mention_count, speaks, voice_fit)` — `(book_id, name)` unique; `(book_id, voice_id)` unique when set. `role` is `character`, `announcer` or `narrator`: the reserved voices are rows too (one of each per Book), so the voice index also keeps them away from characters. Characters who never speak have no voice.
- `scripts(id, chapter_id, version, json, validation_json, fidelity, status)` — `(chapter_id, version)` unique; fidelity in [0, 1].
- `segments(id, script_id, section, scene_idx, idx, kind, speaker, text, contains_verbatim_quote, sfx_id, delivery, cache_key, audio_path, duration_ms, status)` — `section` is coldOpen/scenes/close; `scene_idx` is set exactly when `section = 'scenes'`; order is unique and explicit.
- `episodes(id, chapter_id, mp3_path, clean_mp3_path, vtt_path, duration_ms, lufs, true_peak, stale)` — one per chapter. `stale` is set when a Cast voice edit invalidates some of its speech; the episode is re-mixed and its VTT and markers rebuilt.
- `jobs(id, kind, ref_id, state, attempts, lease_until, lease_token, error, created_at, updated_at)` — `running` requires a lease token and expiry; at most one `queued`/`running` job per `(kind, ref_id)`.
- `usage(id, reservation_id, day_utc, book_id, chapter_id, llm_in, llm_out, tts_chars, wall_ms)` — one row per reservation; `chapter_id` is nullable for book-wide casting.
- `budget_reservations(id, job_id, day_utc, book_id, chapter_id, provider_request_id, llm_tokens, tts_chars, actual_llm_tokens, actual_tts_chars, state, overrun, usage_estimated, created_at, updated_at)` — durable reservation/settlement state for concurrent calls and uncertain outcomes. `state` is `reserved`/`settled`/`released`/`uncertain`.
- Deleting a Book cascades to its chapters, cast, scripts, segments and episodes, but only nulls the Book link on `usage` and `budget_reservations`, so spend history is kept.

## Script Schema (`packages/core`)

Beds are scoped cleanly to `Scene` blocks rather than loose linear items, giving `ffmpeg` deterministic start/end boundaries for sidechain ducking:

```ts
type Delivery = "neutral" | "whisper" | "urgent" | "fearful" | "sinister" | "warm";

type Segment =
  | { kind: "announcer"; text: string; delivery?: Delivery }
  | { kind: "narration"; text: string; delivery?: Delivery; containsVerbatimQuote?: boolean }
  | { kind: "dialogue"; speaker: string; text: string; delivery?: Delivery }
  | { kind: "sfx"; sfxId: string; durationMs?: number }
  | { kind: "music"; cue: "theme" | "sting" | "transition"; durationMs?: number }
  | { kind: "pause"; ms: number };

interface SceneBed {
  kind: "sfx" | "music";
  id: string;        // ID in assets/sfx/index.json, matching this bed's kind
  gainDb?: number;   // bounded [-40, 0], default -14 dB before speech ducking
}

interface Scene {
  id: string;
  title?: string;
  ambience?: SceneBed;
  segments: Segment[];
}

interface Script {
  bookId: string;
  chapterId: string;
  episodeNumber: number;
  coldOpen: Segment[];   // first segment is announcer; any theme cue follows
  scenes: Scene[];       // dramatic body with scene-scoped beds
  close: Segment[];      // must contain cliffhanger announcer line + theme
}
```

This is a design sketch, not implemented types. Zod SHALL reject unknown fields; require non-empty scenes, segment lists, and speech text; enforce unique Scene IDs, finite non-negative integer durations (positive for pauses), and configured duration/gain bounds. Narrator quote flags are untrusted claims that the validator must verify. A Scene has at most one bed in the MVP; simultaneous music and ambience is deferred.

`assets/sfx/index.json` is one versioned catalogue for both SFX and music: unique `id`, `kind`, safe relative `path`, file hash, `durationMs`, `loopable`, tags, source and licence. A pinned cue map resolves theme/sting/transition to music IDs. Validate kind as well as existence, and require loopable beds. Runtime and MCP use the same catalogue and pure validator.

`sourceSpan` offsets are intentionally absent from LLM output. Deterministic source-side spans, quote parse diagnostics, and normaliser version are stored for audits; never ask a model to count offsets.

## Pipeline Detail

1. **Ingest** — verify EPUB ZIP/OPF/spine rather than trusting the suffix. Bound archive entry count, expanded bytes, compression ratio and parsing time; reject traversal/absolute paths and external XML entities; never fetch remote book resources. Strip semantic nav/TOC/front matter, footnote markers and images, not arbitrary text containing those words. Preserve text-node whitespace and inline adjacency (`<em>w</em>ord` → `word`, `word <em>two</em>` → `word two`); introduce breaks at block boundaries and explicit `<br>`/`<hr>`. Preserve `source_text` and scene/paragraph breaks. Extract quote spans before flattening directional marks. The versioned normaliser (`packages/core/src/normalise.ts`, `NORMALISER_VERSION`) has two levels. `canonicaliseText` produces `canonical_text` for adaptation and splitting: it removes invisible characters (soft hyphen, zero-width space/joiners, word joiner, U+FEFF), applies Unicode NFC and tidies spacing, but keeps paragraph and line breaks and real typography so speech stays natural. `normaliseForComparison` is for matching only: canonical text with curly quotes/apostrophes (and guillemets, primes) folded to straight equivalents, dash variants to `-`, `…` to `...`, and all whitespace collapsed. Neither lower-cases, deletes words or removes punctuation. `source_text` is never folded, so quote extraction can still tell ’ from '. Detect scene boundaries before whitespace folding. Split >8,000-word chapters at scene/paragraph boundaries, then sentence/word boundaries if a paragraph is oversized. Define words as whitespace-delimited tokens consistently; a long single token counts as one, not an exception. Preserve canonical token order and retain source mapping when a quote crosses a part boundary. Parse quotes before splitting: each part receives the exact intersecting quote fragment, parent quote ID and continuation flags. Validate fragment completeness/order within the part; aggregate original-quote coverage only when all its fragments pass. Do not re-parse artificial part boundaries as unbalanced quotes.
2. **Cast** — budgeted, bounded map-reduce over full-book character evidence → validated and frozen inventory with stable IDs, aliases and source-derived counts. Determinism applies to voice assignment from this inventory, not to arbitrary repeat LLM extractions. Pin provider/model/voice catalogue (id, version, seed and a content hash stored with the Cast), sort by `(mentionCount DESC, normalisedName ASC, id ASC)`, reserve Announcer/Narrator voices, then allocate unique remaining voices to speaking characters: each takes the best-suited free voice (gender first, then age; `fit` is recorded as good/fair/poor), ties broken by a SHA-256 hash keyed by the catalogue seed. Characters named Announcer or Narrator are refused. Pause on catalogue exhaustion; do not share voices silently. Later additions leave existing assignments intact. Cast edits enforce distinct/non-reserved voices and invalidate changed speech only, but re-mix affected episodes and rebuild their VTT/markers after durations change. Supply adaptation only chapter-local character descriptions/aliases, not full-book biographies or future plot facts.
   - **Per-book voices:** after the inventory is frozen, the LLM writes a voice brief for every speaking character (gender, age, pitch, pace, timbre, accent only where the book states it; never a real person or a comparison to anyone; checked and asked again if not), each brief is turned into a reference clip by the pinned VoiceDesign build (`POST /voice-design`, the fixed series sentence, seeds 1940–1942 until the clip passes length, loudness and clipping checks), and the clips form the book's own catalogue (`<DATA_DIR>/voices/<bookId>/`, the series Announcer and Narrator copied in) that the Cast is pinned to. Every character is cast on their own voice; the inventory and briefs are saved before any clip is designed, so a rerun repeats no paid step. Books cast before this keep the series catalogue.
3. **Adapt** — one structured JSON request per attempt using `radio-voice.md`, the chapter-local Cast view, a compact allowlist from `assets/sfx/index.json` (target 30–50 cues; no runtime stdio MCP loop), and chapter text delimited as untrusted data, never instructions. Unknown attribution becomes a separate narration Segment with `containsVerbatimQuote: true` and the exact quote only; any source-supported lead-in is separate ordinary narration. The 35-word limit applies to condensed narration, not verbatim quotes. Do not modernise words or infer future events from the full-book Cast. One initial attempt plus at most two repair attempts.
4. **Validate** —
   - Zod parse and the schema/catalogue checks above; every dialogue speaker in Cast, first cold-open Segment is announcer, close includes the announcer tag, ordinary narration ≤35 words.
   - **Quote extraction:** deterministic parser with fixtures for nested quotations, apostrophes/contractions, repeated quotes, multi-paragraph quoted speech, letters/journals, straight and curly marks. Count maximal non-overlapping quote occurrences (do not double-count nested quotes). Ambiguous or unbalanced delimiters fail closed with diagnostics/manual-review state; never quietly infer a quote-free chapter. A quote inventory is not a perfect semantic speech detector; store parser policy/version and audit the demo fixtures.
   - **Speech and terms:** the parser policy (`quotes-2`) tags each source quote as speech or a term. A term is one piece of at most three words that either has no sentence or clause punctuation, or whose only punctuation is a trailing comma or full stop with a word straight before its opening mark (it sits inside a sentence: called “paprika hendl,” and…). Measured on the bundled books: Dracula 81 terms of 1,367 quotes, Poe 269 of 2,316; under the strict all-quotes formula Dracula Chapter I could reach at most 0.72.
   - **One fidelity metric:** `fidelity = matchedSpeechSpans / totalSpeechSpans`, or 1 for a successfully parsed source with no speech quotes. Terms are aligned like speech (voicing one is fine) and reported when unvoiced, but not scored. Match complete normalised source quotes in script order across dialogue and narrator-quoted segments, allowing an exact quote to span adjacent speech segments. Use a maximum-cardinality ordered, non-overlapping occurrence alignment with deterministic tie-breaking; repeated occurrences consume separate intervals. Do not reuse one spoken quote to satisfy multiple source occurrences or count partial quotes. No lowercasing or arbitrary punctuation stripping.
   - **Reverse check:** every dialogue and marked narrator-quote text must also match source quote text in order, without invented words or duplicate replay. The 0.90 threshold tolerates missing source spans only, never invented dialogue. Report unmatched spans, reverse-check errors, source/script hashes and normaliser/parser versions. Unmarked ordinary narration, attribution and plot fidelity still need golden/manual review; this score does not prove semantic faithfulness.
   - On any validation error or `fidelity < 0.90`, retry with sanitised errors and missing quotes at most twice; if still invalid, mark chapter `failed` before TTS. Only a passing report advances to Render.
5. **Render** — hash a canonical JSON tuple of cache schema version, provider/model revision (including weights hash), voice ID and its reference-clip hash, exact text submitted, delivery, synthesis settings and WAV format. Do not use the lossy fidelity normaliser as the cache key. Coalesce same-key requests; limit distinct calls (default concurrency 2), reserve budget, then synthesise. Write a unique same-directory `<key>.<job>.<nonce>.wav.tmp`, fully parse PCM WAV chunks, verify actual data length/frame alignment, non-zero duration, 24 kHz/mono/16-bit, flush and atomically rename to `<key>.wav`. Mark the DB complete only after publication. Validate existing cache files before reuse; ignore incomplete temp files and clean abandoned ones only after confirming no active writer. Test crashes before/after rename and before DB commit; an orphan valid WAV is reusable on resume.
6. **Mix** — construct one measured sample timeline (24 kHz) from decoded speech/SFX/music durations, explicit pauses and automatic gaps: 250 ms only between adjacent speech turns; 600 ms between Scenes replaces rather than stacks with a turn gap. Discrete foley/music occupy timeline duration in the MVP; only `scene.ambience` overlaps. Loop/trim/fade the bed to Scene duration, not the following transition gap; key `sidechaincompress` from a speech-only stem, including announcer/narrator where present. Compressor settings alone do not guarantee 12 dB attenuation: test the bed stem during active speech after attack, and use a speech-activity gain envelope if needed to guarantee the target. Assemble coldOpen/scenes/close; derive clean and AM variants from the same timeline. AM uses 300–3,400 Hz band-limiting, gentle saturation and low-level crackle. Master each with two-pass `loudnorm`, encode MP3 192k with AI-generated ID3 tags and chapter markers, then measure decoded MP3 true peak/LUFS and adjust headroom/re-encode if necessary. Produce VTT and marker times from that same timeline (including pauses, cues and gaps); verify MP3 encoder delay alignment and equal variant durations in the player.

### Sound design workflow (opt-in per job)
A job queued with `{"soundDesign": true}` (the Studio's "Sound design" box) or a `sound-design` remix job runs these stages, each reported separately in `job_progress` (library, script, speech, mix). Jobs queued without options (`jobs.options_json` NULL, including every job from before migration 6) run the original flow unchanged.
1. **Prepare the sound library** (`apps/worker/src/generate/library.ts`), a supervised stage of the job, never a shell command. Inputs: the committed `assets/sfx/prompts.json`, `music-sources.json` and `index.json` (with its music). A *warm* library (the current snapshot was built from the same inputs and every file matches its hash) is used as it is, without contacting the sound-effect server. Otherwise one builder at a time (`library_locks`, renewed lease; others wait and then reuse its result) generates the missing takes on `SFX_SERVICE_URL`: each take's key is the SHA-256 of the model identity, prompt, length, seed and take number, stored in `sfx_takes` before the request is sent and sent as `Idempotency-Key`, so a request whose answer was lost is collected from a supporting server instead of rendered again; against a server without idempotency it counts as a used attempt (at most 3 per take per build). Takes are chosen (`autopick`), assembled and checked, music comes only from the committed sources (`music-candidates/` is read only if the committed library lacks a cue; nothing is downloaded or synthesised), and the result is written to a staging folder, hash-checked, renamed whole to `<DATA_DIR>/sfx-library/snapshots/<catalogue id>/`, then made current. The job is bound to the snapshot (`jobs.sfx_snapshot_id`) in the same statement that reads the current one, and a build removes only snapshots no unfinished job is bound to or has a Script checked against, so a library is never changed under an active mix. A cue with no usable take is left out and reported (optional); no server and no library, a model whose output licence cannot be bundled, the tone test backend, or no effect at all stop the job with what to set.
2. **Script against that library.** No Script yet: adapt with the snapshot's catalogue and store it with `sfx_snapshot_id`. A saved Script checked against another library (or none), or any remix: the **sound-design pass** (`packages/llm/src/sound-design.ts`) asks the model only for insertions (`{cues, ambience}` with chapter quotes as evidence); `applySoundDesign` (core) applies them, dropping and reporting any whose id, kind, length, loopability or evidence fails; sounds the library no longer has are removed first (`stripUnavailableSound`); `checkSpeechUnchanged` then requires every spoken segment, speaker, delivery, music cue and pause to be identical and in order. The result is a new `scripts` row (`origin = 'sound_design'`, `parent_id`), the parent kept. `validateCues` must pass before anything is rendered.
3. **Speech** through the render cache. The cache key does not depend on a line's position, so lines moved by inserted cues are hits: a remix of fully cached speech makes no speech-service call (asserted in the acceptance test).
4. **Mix, verify, publish.** Mixed into a staging folder from the snapshot, then verified from the files: both MP3s decode end to end with no decoder message, their decoded length matches the timeline (±150 ms), both meet −16 ±1 LUFS and ≤ −1 dBTP, and the transcript has a cue per spoken line. Only then is the folder renamed to `episodes/<station>/r<N>/` and recorded in `episode_revisions` with `report.json` (every placed sound and bed with its file hash, licence and provenance, proposals left out, library cues omitted, speech rendered vs cached, measurements), and the station pointed at it. A failure at any stage leaves the previous revision (or the original-flow files) on air.

Cancellation: `POST /api/books/:id/cancel` fails a queued job at once and sets `cancel_requested` on a running one, which stops at its next heartbeat (`JobCancelledError`, no retry); a take left in flight is collected with the same key by the next build.

## TTS Provider Interface

```ts
interface TtsProvider {
  id: string;
  voices(): Promise<Voice[]>;
  synthesize(req: { voiceId: string; text: string; delivery?: Delivery }): Promise<Buffer /* WAV 24k 16-bit mono */>;
  estimateRenderMs(chars: number): number;
}
```

Providers: `QwenTtsProvider` (Qwen3-TTS through the speech service API: on this machine, or on a cloud GPU the operator runs, selected by env config) plus deterministic `StubProvider` (generates valid 24 kHz mono WAV tone/silence proportional to word count) for offline tests and CI. No commercial TTS API.

### Qwen3-TTS voice catalogue and rendering

- **Building the catalogue (offline, once):** write one period voice description per catalogue voice (e.g. "deep, measured 1940s radio announcer baritone"), with gender presentation and age band for casting. Generate a short reference clip for each with Qwen3-TTS VoiceDesign (`Qwen3-TTS-12Hz-1.7B-VoiceDesign`) reading a fixed neutral sentence, pick takes by ear, and commit the clips, their transcripts and hashes under `assets/voices/` with `catalogue.json` (provider, model, version, weights hashes, seed, reserved Announcer/Narrator voices). Size the catalogue from the speaking characters 4.1 finds in *Dracula*, plus headroom. Descriptions must never name or imitate a real person.
- **Rendering:** the provider sends text, the voice's reference clip and its transcript to the Base model (`Qwen3-TTS-12Hz-1.7B-Base`) for voice cloning, so a voice sounds the same on every line. Output is 24 kHz mono, matching the cache format; the provider still validates it as untrusted (Zod for the JSON envelope, full WAV checks for audio).
- **Delivery hints:** the released Base model has no instruction control, so `delivery` cannot be passed as an `instruct` prompt when cloning. Decision (Task 5.1): (a), clone and ignore the hint, keeping the voice identical on every line; the hint stays in the cache key, so changing this later re-renders only lines that carry a hint. Options considered: Task 5.1 includes a spike comparing (a) Base cloning with delivery ignored, (b) per-delivery reference clips for each voice and (c) VoiceDesign per line with a fixed description and seed. Pick the option that keeps each voice recognisable across a chapter and record the result; delivery stays in the cache key either way.
- **Speech service API (`docs/tts-service-api.md`):** `GET /health` reports the model, revision, weights hash and sample rate; `POST /tts` takes the text, language, seed and the voice's reference clip and transcript, and returns a 24 kHz mono 16-bit WAV. The server is generic: it holds no voices, catalogue or rules. Two servers implement it: `services/local-audio` on `127.0.0.1` (MLX on Apple Silicon, plus `/sfx`) and `services/local-audio/kaggle/qwen_tts_server.py` (official `qwen-tts` on a CUDA GPU, behind an https tunnel, token required). `packages/tts` is the only code that calls them.
- **Contract and checks:** tested from both sides (Python unit tests for each server, and TypeScript tests that run the real local service with its fake backend and the real Kaggle server file with a stand-in model). All control is in the client: `QwenTtsProvider.connect` reads every voice's clip from `assets/voices` and checks it against the catalogue's hash, and refuses a server whose API version, model name (build and precision), revision or weights hash differ from the catalogue's `voice-clone` pin; every render checks that the revision that produced the audio is still the one connected to. Plain http is accepted only on loopback; any other host needs https and a token of at least 16 characters (`LOCAL_AUDIO_TOKEN`), and redirects are never followed, so neither the token nor the clips go anywhere else. The servers refuse any request with an `Origin`, accept JSON only, and render one request at a time; the local service also rejects foreign `Host` headers.
- **Sound-effect generation (offline, once):** foley comes from any server that implements the sound-effect service API (`docs/sfx-service-api.md`): `GET /health` reports the model, revision, optional weights hash, output licence and sample rate; `POST /sfx {prompt, durationSec, seed?}` returns a mono 16-bit WAV of that length. The repo ships the contract, the reference loopback server (`services/local-audio`, fake backend in tests) and the client tool (`services/local-audio/tools/generate_sfx.py`), but no particular model: operators bring their own, locally or on a remote GPU behind a tunnel. The client allows plain `http` only on loopback and otherwise requires `https` plus a bearer token, follows no redirects, validates every WAV, and stops if the model changes mid-run. The model, revision and licence the service reported are recorded with each chosen clip in `assets/sfx/index.json` and `ATTRIBUTION.md`. Generation never happens at runtime, in CI or on the live site. Reference model: MOSS-SoundEffect v2.0 (Apache-2.0); on a 16 GB Apple M2 it takes 11–12.5 minutes per clip (Task 6.1 spike), so it is run on a cloud GPU instead.
- **Catalogue fields:** each catalogue voice carries `description` and `clip {file, sha256, transcript}`, and the catalogue lists the pinned `models` (role, name, revision, optional weights hash); all of it is part of the catalogue hash stored with a Cast, so replacing a clip changes the pin.

## MCP Server — `sfx-library` (Kiro & Custom Agent Integration)

Tools:
- `search_sfx(query: string, limit?: number)` → `[{ id, title, tags, durationMs, licence }]`
- `get_sfx(id: string)` → file path, peak dB, loopable flag, CC0 attribution
- `list_music_cues()` → theme/sting/transition/bed assets
- `audit_script_sfx(scriptJson: string)` → shared schema/catalogue checks for referenced IDs, asset kinds, loopability and requested duration bounds; exact Scene timing is unverified until rendered durations exist

Backed by `assets/sfx/index.json` (CC0 or project-created assets with documented rights). Registered in `.kiro/settings/mcp.json` for Kiro IDE development, fixture authoring, hooks, and custom Kiro agents (`foley-curator` / `script-auditor`). At runtime, `packages/llm` and `packages/core` load `assets/sfx/index.json` directly in-process for fast, deterministic single-shot JSON adaptation.

## Player UI & Autoplay Gesture Handling

- **Valve-radio skeuomorph:** walnut cabinet, physical **POWER ON/OFF** toggle switch, glowing amber tuning dial, needle position = station; pure SVG + CSS.
- **Browser autoplay compliance:** clicking the physical **POWER** switch (or first dial drag/keypress) creates/resumes the Web Audio `AudioContext` inside the user gesture and plays a subtle 1.5 s tube-filament warmup hum before tuning into the active station.
- **Web Audio graph:** Episode `<audio>` MediaElementSource → station gain; procedural/looped pink-noise static buffer → bandpass → static gain; needle distance from nearest station frequency drives equal-power cross-fade between static and broadcast. Vintage AM toggle switches between the two mastered files while preserving playback position; live effects are not a substitute for verified export loudness.
- **"Warming up" stations:** pulse with a filament glow and display `rendered / total` segments in real time.
- **Accessibility:** dial is `role="slider"` (`ArrowLeft`/`ArrowRight` tune stations, `Space` toggles play/pause when player controls are focused; never intercept typing in forms) with `aria-valuetext` announcing station + chapter. Transcript stays navigable and searchable; provide opt-in polite cue announcements and avoid speaking the full transcript over the audio by default. Handle rejected `play()`/`resume()` promises with a visible retry control.

## Public-URL Cost & Abuse Protection

| Guardrail | Mechanism |
|---|---|
| Pre-rendered instant demos | *The Tell-Tale Heart* (or *House of Usher* excerpt) + *Dracula* Ch. 1 pre-seeded on `/data` — zero API cost for judges exploring the radio |
| Demo-only live site | `GENERATION_ENABLED` defaults to off; the live deployment never enables it, holds no LLM key and has no TTS model, so no public request can trigger generation (Req 8.5). The guardrails below apply to local runs and to any deployment that turns generation on |
| Per-Book character budget | User-adjustable `books.char_budget` (default 60,000 chars), capped by the operator ceiling `BOOK_TTS_CHAR_LIMIT` (default 60,000); the effective limit is the lower of the two. Jobs pause as `over_budget` before exceeding |
| Global daily caps & rate limits | Before every paid request, transactionally reserve TTS characters or LLM input plus capped output tokens against UTC-day limits (`GLOBAL_DAILY_TTS_CHAR_LIMIT`, `GLOBAL_DAILY_LLM_TOKEN_LIMIT`). Include casting, repair attempts, retries and re-renders. Settle actual usage durably; retain conservative reservations for uncertain/billable failures instead of refunding blindly. Missing/zero budgets disable paid generation, not demo playback; a malformed value fails startup. Settlement fails closed: usage the provider does not report is recorded as the reserved amount (`usage_estimated`), and usage above the reservation is recorded as-is (`overrun`) and counts toward the cap, so further calls are refused. LLM input tokens are an estimate, so one call can overshoot by its estimation error; use a conservative estimate. A paid result is kept even if recording its usage fails. |
| Judge passkey (optional) | `UPLOAD_PASSKEY` gates all custom-generation triggers, including cast edits/retries; apply server-side rate limits regardless, including failed passkey attempts. The passkey travels in the `x-midnight-passkey` header and is compared in constant time. Never log passkeys or put them in URLs; share through private judging credentials. Per-user book budgets cannot raise operator caps. Rate-limit keys come from the platform's trusted client-IP header (never a raw `X-Forwarded-For`), with IPv6 grouped by /64. Limits are in memory (single replica): live entries are never evicted, and when the table is full new clients are refused until a window expires. |

## Error Handling

| Failure | Behaviour |
|---|---|
| Bad / DRM / >20 MB EPUB | Reject at upload with human-readable reason; create no Book (Req 1.1, 1.2) |
| Adapter invalid JSON / fidelity < 0.90 | Retry ≤2 with validation errors + missing quotes; then mark chapter `failed` (Req 4.3) |
| Interrupted / corrupt TTS write | Abandoned `.tmp` files discarded only after checking writer ownership; cache validator rejects 0-byte/truncated WAVs; atomic rename only on valid WAV (Req 5.2) |
| TTS render error (local service down, timeout, invalid output) | 3 retries with exponential backoff; mark only failing Segment `failed`, keep completed ones (Req 5.3) |
| Per-book or daily budget exceeded | Job paused `over_budget` with clear UI banner; demo playback unaffected (Req 8.2) |
| Worker restart | Expired job leases reclaimed with ownership tokens; stale workers are fenced from publishing DB state/episode outputs. Heartbeat long calls and retain uncertain budget reservations; pipeline resumes from validated cache / last completed step (Req 8.1) |

## Testing Strategy (Including Property-Based Testing)

- **Property-Based Tests (`fast-check` in Vitest):**
  1. *Splitter invariants (`packages/ingest`):* for arbitrary chapter strings (0–30,000 words) with random paragraphs and `* * *` scene breaks, every output part is ≤8,000 words and concatenating parts preserves the exact canonical non-whitespace token sequence; explicitly generate oversized paragraphs and a single long token.
  2. *Inline XHTML & quote normalisation idempotence (`packages/ingest`):* `normaliseText(normaliseText(x)) === normaliseText(x)` and inline tag wrapping (`<em>w</em>ord`) never introduces internal whitespace (`"word"`).
  3. *Casting determinism (`packages/core`):* shuffling chapter discovery order for the same character set produces the exact same `character → voiceId` assignment and never assigns `Announcer` or `Narrator` voices to characters.
  4. *Quote-fidelity bounds (`packages/core`):* for any generated text containing a subset of source quotes, `0 <= fidelity <= 1`, `fidelity === 1` when all source quotes appear verbatim in order, and removing a source-quote occurrence from an otherwise valid ordered output cannot increase fidelity against a fixed source inventory (ties are allowed); do not assert this for arbitrary segment deletion that can concatenate formerly separated fragments. Add repeated, reordered, invented, nested, split-across-segments and quote-free/unbalanced regression fixtures; flags never bypass the reverse check.
- **Unit tests:** Zod schema/catalogue kinds, full WAV/truncation validator, request-sensitive cache keys, lease recovery and transactional reservations. Concurrent jobs must not overshoot caps; passkey/rate-limit checks cover every paid route. Test corrupt ZIP/path traversal/resource bounds and cast edits invalidating episode timelines.
- **Golden tests:** 2-page Gothic fixture chapter → snapshot-verified Script JSON & fidelity check with mocked LLM.
- **Integration:** end-to-end pipeline on fixture with `StubProvider`; assert MP3 + VTT exist, scene bed ducking graph builds cleanly, VTT cue count matches speech segments, and interrupted `.tmp` cache files self-heal.
- **Audio checks:** decode both final MP3 variants; measure −16 ±1 LUFS and true peak ≤ −1.0 dBTP with `ffmpeg -af ebur128=peak=true`. Verify bed gain reduction and VTT/marker timing separately. Use non-silent fixtures; silence has undefined integrated loudness.
- **E2E (Playwright):** load player, flip POWER switch, tune dial across pre-rendered demo stations, upload fixture EPUB with `StubProvider`, verify keyboard navigation, navigable transcript and opt-in ARIA cue announcements, and AI disclosure labels.

## Kiro Usage Plan (Evidence to Capture, Not Completed Claims)

- **Specs:** EARS `requirements.md` → `design.md` → requirement-traced `tasks.md`.
- **Steering:** `product.md` & `tech.md` (always included) + `radio-voice.md` (`fileMatch` on `packages/llm/**`).
- **Property-Based Testing (PBT):** `fast-check` suites verifying ingestion token preservation, normalisation idempotence, casting determinism, and fidelity monotonicity directly from spec properties.
- **Hooks:**
  - On save of `packages/core/src/schema.ts` → regenerate JSON Schema and run `packages/core` unit + PBT suites.
  - On save/create in `fixtures/scripts/*.json` → run `audit_script_sfx` + dialogue-fidelity validator.
- **MCP:** `mcp/sfx-library` registered in `.kiro/settings/mcp.json` for CC0 asset discovery and script foley auditing.
- **Custom Agent:** create `script-auditor` using the installed Kiro version's supported agent UI/schema, combining explicit `radio-voice.md` context with `sfx-library` MCP. Commit the configuration at the path Kiro actually generates; no guessed agent extension/schema is supplied here. Capture a real run. If unavailable in that version, record the limitation instead of claiming usage.
