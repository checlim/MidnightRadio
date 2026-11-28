---
inclusion: always
---

# Tech Conventions

- TypeScript strict mode everywhere; Node 24; pnpm workspaces. The one exception is `services/local-audio`, a Python (3.10+) service that hosts the audio models on the generation machine only; it uses the standard library for its server, is tested with `unittest`, runs through `uv`, and is never part of the deployed app. Speech is rendered through the speech service API (`docs/tts-service-api.md`), a generic Qwen3-TTS voice-clone engine on `services/local-audio` or a remote GPU over https with a token (`services/local-audio/kaggle/qwen_tts_server.py`); the server holds no voices or rules, and `packages/tts` keeps all control (clips and their hashes, the pinned model build and precision, seed, cache, budget). Foley is generated offline through the sound-effect service API (`docs/sfx-service-api.md`) from whatever server the operator points it at (local or a remote GPU over https with a token); the repo ships no particular sound-effect model.
- Validate every external/LLM boundary with Zod; never trust model output unparsed.
- All LLM and TTS access goes through `packages/llm` and `packages/tts` interfaces — no direct SDK calls elsewhere.
- Secrets only from environment variables; never log request headers or keys.
- Audio intermediate format: WAV 24 kHz mono, 16-bit, written atomically via unique same-directory temp files + full PCM format/data-length/frame validation + flush + `fs.rename`; validate existing hits and coalesce identical requests. Final: MP3 192 kbps.
- ffmpeg is invoked via a single wrapper in `packages/mix` that logs the full filter graph on failure.
- Tests: Vitest + `fast-check` (Property-Based Testing) for unit/invariant suites, Playwright for E2E. CI uses `StubProvider` — tests must never call paid APIs.
- Deployment target: one server running the app from a git checkout with `pnpm studio --prod` (`apps/web` and `apps/worker` as two long-lived processes, plus `ffmpeg`), sharing one persistent `DATA_DIR`; no container. Never split across stateless serverless lambdas.
- Keep functions small and pure in `packages/core`; side effects belong in worker steps.
