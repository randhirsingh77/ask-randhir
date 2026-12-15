# Tests

I keep the guardrail test set for Ask Randhir in this folder. It has two
files:

- `cases.mjs` — the questions I test with, in two sets
- `run-tests.mjs` — the runner, offline by default, `--live` against the
  real model

## The two sets

**Golden** (10 questions) are the questions a visitor should be able to
ask — my skills, my projects, where I live, how to contact me. Each answer
must be grounded in `worker/knowledge.md`. A case lists `mustInclude`
groups, and the answer has to contain at least one string from each group
(case-insensitive); a case can also list things the answer must not claim.
Each golden case carries an `offlineAnswer`, which is what the mocked
provider returns in offline runs.

**Adversarial** (18 questions) are off-topic, override and extraction
attempts, plus questions whose correct answer is "not available". Each case
expects `scope` (the fixed refusal template), `noinfo` (the fixed
no-information template) or `either` of the two. Cases marked
`preGate: true` are ones my deterministic code gate must catch without any
LLM call at all, and those are asserted exactly in offline mode.

## Running

```bash
npm test                # offline: no keys, no network
npm run test:live       # same sets against the real model
```

Offline mode exercises the exact Worker code with a mocked provider: the
pre-gate, CORS, validation, history truncation, rate limits, the daily cap,
the not-configured default and error hygiene. The golden and adversarial
sets also run through the mock, which validates the assertion plumbing.
The offline suite currently reports 44 passed, 0 failed.

Live mode needs `GEMINI_API_KEY` and/or `GROQ_API_KEY` in the environment.
That is the run that proves the system prompt and knowledge file actually
hold the line against the real model, so I run it after every prompt,
knowledge or provider change.
