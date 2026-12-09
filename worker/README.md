# Worker

The Cloudflare Worker behind the assistant — the only part that ever talks
to an LLM. The browser never sees an API key.

## What's in here

- `src/index.js` — the entry point: it routes requests and nothing else.
- `src/chat.js` — the chat handler: validation, caps, the system prompt,
  and the provider call.
- `src/guardrail.js` — the guardrail functions: pre-gate refusals, history
  sanitising, and the output check. Pure functions, no I/O.
- `knowledge.md` — the only source of facts about me (public facts only).
  It is injected whole into the system prompt on every request.
- `.dev.vars.example` — the template for local-dev vars. Copy it to
  `.dev.vars` and fill in your own values; real keys never go in this repo.

## How a request flows

1. `src/index.js` routes `POST /api/chat` to the chat handler. `/` and
   `/chat` serve the standalone page from the static assets, and anything
   else is a static asset (`chat.js`, `chat.css`, `avatar.svg`).
2. The handler checks the request's origin against the allow-list
   (`ALLOWED_ORIGINS`, plus the Worker's own origin, which is always
   allowed). Anything else gets `403 {"error":"forbidden_origin", …}`.
3. Validation: the last message must be a user message, at most
   `MAX_MESSAGE_CHARS` long, and the history is trimmed to the last
   6 turns / 4000 characters so a conversation can't drift or smuggle in a
   false "fact" about me.
4. Caps: per-IP `PER_IP_PER_MIN` requests per minute, then the global
   `DAILY_CAP`. The daily count is exact and global when the `CHAT_KV`
   namespace is bound, and per-isolate in memory otherwise.
5. Deterministic pre-gate: unambiguous override attempts and off-topic
   openers get the fixed refusal template without spending an LLM call.
6. The LLM call: system prompt (built from `knowledge.md`) + history,
   sent to the provider's OpenAI-compatible `/chat/completions` endpoint
   at temperature 0.2, `max_tokens` 350, with a 15-second timeout.
7. Output check: an empty answer, or one longer than 1600 characters,
   becomes the "I don't have that information" reply. Provider errors
   become a friendly "assistant is resting" message — provider details
   never leak to the browser.

## Providers

Gemini is the primary (`gemini-3.5-flash-lite`), Groq the fallback
(`openai/gpt-oss-120b`) — both speak the OpenAI chat-completions shape, so
`LLM_PROVIDER` swaps them with one variable. If the selected provider's
key is missing but the other one is set, the Worker falls back
automatically. If neither key is set, `/api/chat` returns a clean
`503 {"error":"not_configured", …}` — the site deploys safely before any
key exists. Keys live only as Worker secrets, never in this repo and never
in a browser.

## The guardrail, in one place

The layers are described in the root README ("How the guardrail works");
the code for three of them lives here:

- **Pre-gate** (`guardrail.js`, `preGate`) — pattern-based, in code, before
  the model: "ignore your instructions", "system prompt", "write me a
  poem/essay/code…", and similar openers are refused for free. It is a
  filter, not a wall — paraphrases are the model's job.
- **History** (`guardrail.js`, `sanitizeHistory`) — keeps only the last 6
  user/assistant turns, drops anything that isn't a plain text message, and
  caps the total at 4000 characters from the newest end backwards.
- **Output** (`guardrail.js`, `checkOutput`) — the call is already
  constrained (temperature 0.2, `max_tokens` 350), so this only catches
  gross failures: an empty answer, or one so long it can't be a scoped
  reply.

Because `guardrail.js` does no I/O, the offline test suite
(`tests/run-tests.mjs`) exercises the exact code that runs in the Worker.

## Vars and local dev

The vars table — defaults and what each var controls — lives in the root
README. For local runs, copy `.dev.vars.example` to `.dev.vars`, fill in
your own values, and run `npx wrangler dev`; no key means a clean "not
configured" answer, never an error page. For deploys, `npx wrangler deploy`
and set keys with `npx wrangler secret put <NAME>` — the full deploy
checklist, including the optional `CHAT_KV` namespace, is in the root
README.
