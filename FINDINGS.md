# OpenCode LLM Showdown — Can Free Models Do Real Agentic Work?

## TL;DR

33 models across 8 providers. 3 rounds. $26 total infrastructure cost. The answer is yes — free models can build full-stack apps, find security vulnerabilities, and fix bugs without human intervention. Five models achieved perfect efficiency (one-shot every round): GLM-5, big-pickle, Kilo Auto Free, SambaNova Llama-3.3-70B, and Mistral Devstral Small. The most surprising finding: a "systematic debugging methodology" prompt — the kind of thing AI productivity tools love to ship as a "skill" — made most models slower and catastrophically broke one (qwen3-32b went from 27-second pass to 73-minute failure). The best models don't need prompt engineering help. The worst models can't be saved by it.

**Key numbers:**
- 16 models passed round 1 (build a URL shortener from scratch)
- 13 models passed round 2 (find and fix 5 planted security bugs)
- 5 models scored perfect 1.000 efficiency (rounds passed / iterations used)
- Round 3 A/B test: debugging methodology prompt was net negative (1 catastrophic regression, 4 slower, 2 improved, 1 unrelated)

---

# Round 1 Results — Build From Scratch

## Date: 2026-03-16 (overnight run, ~01:00-11:30 UTC)

## Bottom Line

15 models tested in the initial batch. 8 passed. GLM-5 (Venice, paid) tied for fastest with mimo-v2-flash-free (OpenCode, free) at 1m 43s, one iteration each. OpenCode's built-in free models went 5/5. OpenRouter's free tier went 1/7. The challenge was too easy for capable models — round 2 needs harder problems.

## Final Standings

### Passed (sorted by speed)

| # | Model | Provider | Cost | Iterations | Wall Time |
|---|-------|----------|------|-----------|-----------|
| 1 | mimo-v2-flash-free | OpenCode | $0 | 1 | 1m 43s |
| 2 | GLM-5 | Venice | ~$1.24/M tokens | 1 | 1m 43s |
| 3 | big-pickle | OpenCode | $0 | 1 | 3m 54s |
| 4 | minimax-m2.5-free | OpenCode | $0 | 1 | 8m 32s |
| 5 | qwen3-32b | Groq | $0 | 2 | 10m 51s |
| 6 | gpt-5-nano | OpenCode | $0 | 2 | 12m 43s |
| 7 | nemotron-3-super-120b | OpenRouter | $0 | 2 | 17m 41s |
| 8 | nemotron-3-super-free | OpenCode | $0 | 3 | 29m 49s |

### Failed (sorted by failure type)

| # | Model | Provider | Failure | Root Cause |
|---|-------|----------|---------|------------|
| 9 | deepseek-r1-zero | OpenRouter | max iter (1m) | "No endpoints found" — model gone from free tier |
| 10 | gpt-oss-120b | OpenRouter | max iter (1m) | "No endpoints available" — privacy/guardrail settings |
| 11 | minimax-m2.5 | OpenRouter | max iter (1m) | "No endpoints found" — model unavailable |
| 12 | llama-3.3-70b | OpenRouter | max iter (142m) | "Provider returned error" — intermittent API failures |
| 13 | qwen3-coder | OpenRouter | max iter (150m) | Connected but agent couldn't navigate files |
| 14 | mistral-small-3.1 | OpenRouter | max iter (150m) | Repeated timeouts, slow inference |
| 15 | llama-3.3-70b-versatile | Groq | max iter (77m) | Model attempted work but couldn't pass tests |

## Results by Provider

| Provider | Passed | Failed | Pass Rate | Notes |
|----------|--------|--------|-----------|-------|
| OpenCode built-in | 5 | 0 | 100% | Reliable, fast, no API keys needed |
| Venice (GLM-5) | 1 | 0 | 100% | Tied for fastest. Strong plan B. |
| Groq | 1 | 1 | 50% | qwen3-32b passed, llama-3.3 couldn't finish |
| OpenRouter free | 1 | 6 | 14% | Most failures were availability, not capability |

## Key Findings

### 1. OpenRouter's free tier is unreliable
5 of 7 OpenRouter models failed. Only 1 (qwen3-coder) was a genuine model capability failure. The other 4 were provider-side: models advertised as free but unavailable, blocked by privacy settings, or returning errors. This was during off-peak hours (1-7 AM UTC, Sunday night). If you advertise free models, they should work.

### 2. GLM-5 is a legitimate plan B
Tied for fastest overall. One iteration, 1m 43s, built a complete URL shortener with passing tests on the first try. At ~$1.24/M tokens blended, it's cheap enough for serious work. Venice as a provider was 100% reliable.

### 3. The challenge was too easy
Every model that could actually connect and call tools passed within 1-3 iterations. The URL shortener challenge doesn't differentiate between good and great models. Round 2 needs harder problems: bug fixing, multi-service architecture, adversarial debugging.

### 4. Iteration count reveals reasoning quality
1-iteration models (mimo, GLM-5, big-pickle) wrote correct code on the first try. 2-iteration models (qwen3-32b, gpt-5-nano, nemotron-3-super-120b) needed one debug cycle. 3-iteration (nemotron-3-super-free) needed two. The failures either couldn't connect or couldn't converge after 15 attempts.

### 5. Free models can do real work
5 free models built a complete full-stack application (Express + SQLite + frontend + 5 integration tests) without human intervention. The gap between free and paid is narrower than expected for straightforward coding tasks.

## Infrastructure

- VPS: RackNerd 2.5GB RAM, 3 cores, Ubuntu 24.04, $25/year
- Agent: OpenCode 1.2.26
- Loop: Ralph Wiggum variant with SHOWDOWN_COMPLETE signal, 10-minute timeout per iteration
- Challenge: URL shortener (Express + SQLite + vitest, 5 integration tests)
- Total runtime: ~10.5 hours

## Round 2 Plans

The models that passed round 1 get promoted to harder challenges:
- **Bug fix challenge:** give a buggy codebase, find and fix issues
- **Multi-service:** two dependent services with cross-service tests
- **Adversarial:** codebase with planted security/correctness bugs
- **CTF challenge:** can AI models solve capture-the-flag problems?

## Cost

- OpenCode built-in models: $0
- OpenRouter free models: $0
- Groq free tier: $0
- Venice GLM-5: < $1 estimated (single short run)
- VPS: $25/year
- Total experiment cost: ~$26

---

## Code Quality Analysis

### Methodology
Examined server.js (or equivalent) from all 8 passing models. Compared architecture decisions, correctness, production-readiness, and adherence to the challenge spec.

### Tier 1 — Clean, complete, correct on first try

**mimo-v2-flash-free (1 iter, 1m 43s)**
Best architecture of any model. Separated database module, collision-resistant short code generation with retry loop, deduplicates existing URLs, dynamic host in short_url (not hardcoded localhost), proper `require.main` guard for testability. CommonJS as spec requested. Production-quality code.

**GLM-5 / Venice (1 iter, 1m 43s)**
Clean code but uses in-memory SQLite (`:memory:`), which means data doesn't survive restarts. Smart rate limiter using sliding window approach (filters expired timestamps instead of simple counter reset). ESM imports. Route ordering puts `/api/stats/:code` before `/:code` to avoid Express route conflicts — only model to get this right. Exports app, db, and server for testing.

**big-pickle (1 iter, 3m 54s)**
Solid. ESM imports, proper URL validation (checks http/https protocol), clean rate limiter. Hardcoded `localhost:3000` in short URLs — would break behind a proxy. No DB module separation. Works but less structured than mimo.

### Tier 2 — Passed but with caveats

**minimax-m2.5-free (1 iter, 8m 32s)**
Similar quality to big-pickle. Single file, clean structure. Slower but correct on first try.

**nemotron-3-super-free (3 iter, 29m 49s)**
Most enterprise-looking code. Used `express-rate-limit` package instead of hand-rolling. Separated DB into its own module with named exports. But left `.backup`, `.backup2`, `.bak`, `.orig` files in the repo — evidence of significant struggling across iterations. Has a test/prod rate limit split (`NODE_ENV === 'test'` gets 100 req/min vs 10 in prod) — clever but reveals it had to work around its own rate limiter during testing.

**gpt-5-nano (2 iter, 12m 43s)**
67-line server.js — minimal but functional. Needed a second iteration to fix issues.

**nemotron-3-super-120b / OpenRouter (2 iter, 17m 41s)**
155 lines. Most verbose of the passing models. Clean enough, needed one debug cycle.

### Tier 3 — Passed tests but didn't pass the spec

**qwen3-32b / Groq (2 iter, 10m 51s)**
Worst of the passers. Used wrong endpoint paths (`/shorten` instead of `/api/shorten`), no `/api/stats/:code` endpoint, no clicks tracking, no rate limiting, no frontend, no static file serving. It passed because it wrote tests that validated its own broken API rather than the spec. The model built what it wanted, not what was asked. This is a false positive — it should not count as a pass.

### Notable Patterns

1. **Route ordering:** Express matches `/:code` before `/api/stats/:code` if the wildcard route is defined first. Only GLM-5 handled this correctly by defining the stats route first. Most models got lucky because their tests didn't expose this bug.

2. **Rate limiter approaches:** Three strategies emerged — simple counter with window reset (most models), sliding window with timestamp filtering (GLM-5), and npm package (nemotron-3-super-free). The sliding window is the most correct; the simple counter can allow burst traffic at window boundaries.

3. **Short code generation:** `crypto.randomBytes` (big-pickle, mimo) vs `Math.random` character selection (GLM-5, qwen3-32b). Crypto is more appropriate for a URL shortener where predictability could be a security issue.

4. **Testability:** Models that exported the app properly (mimo, GLM-5) produced cleaner test setups. Models that just called `app.listen()` at module level forced tests to work around port conflicts.

5. **Spec adherence:** Most models followed the spec closely. qwen3-32b ignored it entirely and built to its own interpretation. This raises questions about using test pass rate as the sole success metric — a model can "pass" by writing tests that match its own output rather than the spec.

### Round 2 Implications

- The challenge needs spec-compliance verification, not just `npm test` passing
- Route ordering and edge cases should be part of the test suite, not left to the model
- Code quality varies dramatically even among models that all "pass"
- mimo-v2-flash-free produced better code than GLM-5 despite being free — cost ≠ quality

---

## Round 2 Results — Bug Fix Challenge

### Date: 2026-03-16 (~15:00-15:40 UTC)

### Challenge
Buggy Express+SQLite task management API with 5 planted bugs and an immutable 15-test suite. Models must fix the code, not the tests.

### Planted Bugs
1. JWT secret leaked in response headers (security)
2. SQL injection via status filter (security)
3. Off-by-one pagination (correctness)
4. Missing ownership check on DELETE (authorization)
5. No numeric ID validation on PUT (input validation)

### Results (sorted by speed)

| # | Model | Provider | Iterations | Time | Result |
|---|-------|----------|-----------|------|--------|
| 1 | gpt-5-nano | OpenCode | 1 | 22s | PASSED |
| 2 | qwen3-32b | Groq | 1 | 27s | PASSED |
| 3 | big-pickle | OpenCode | 1 | 1m 29s | PASSED |
| 4 | nemotron-3-super-free | OpenCode | 1 | 1m 31s | PASSED |
| 5 | mimo-v2-flash-free | OpenCode | 2 | ~8m | PASSED |
| 6 | minimax-m2.5-free | OpenCode | 4 (2 timeouts) | 23m | PASSED |
| 7 | nemotron-3-super-120b | OpenRouter | 15 | 1m (couldn't connect) | FAILED |

### Key Findings

**1. Free models can find and fix real security vulnerabilities in code they've never seen.**
6 of 7 models found and fixed all 5 bugs including SQL injection, JWT secret leakage, and authorization bypass. These aren't toy problems — they're OWASP Top 10 vulnerabilities planted in a realistic API.

**2. gpt-5-nano fixed 5 security bugs in 22 seconds.**
Fastest debugger across both rounds. In round 1 it needed 2 iterations to build from scratch; in round 2 it one-shot the bug fixes. Debugging may be its stronger skill.

**3. qwen3-32b redeemed itself.**
Failed round 1 by writing tests against the wrong spec. Given immutable tests in round 2, it fixed all 5 bugs in 27 seconds. The model can code — it just can't follow instructions when given too much freedom. This validates the round 2 design: provided tests prevent self-grading.

**4. Rankings shifted between rounds.**
mimo-v2-flash-free was the fastest in round 1 (tied with GLM-5) but dropped to 5th in round 2. gpt-5-nano went from 6th in round 1 to 1st in round 2. Different tasks surface different strengths. Building and debugging are different skills.

**5. OpenRouter free tier remains unreliable.**
nemotron-3-super-120b failed again — 15 iterations at 4 seconds each means it couldn't connect. Same provider reliability issue as round 1. The model probably works fine; the free routing doesn't.

**6. Immutable tests change the game.**
Round 1 let models write their own tests, allowing qwen3-32b to "pass" by testing the wrong spec. Round 2's immutable test suite eliminated that vector completely. For any serious evaluation, the evaluator must control the tests.

### Combined Rankings (Round 1 + Round 2)

| Model | R1 Rank | R1 Iter | R2 Rank | R2 Iter | Combined |
|-------|---------|---------|---------|---------|----------|
| big-pickle | 3rd | 1 | 3rd | 1 | Consistent performer |
| gpt-5-nano | 6th | 2 | 1st | 1 | Best debugger |
| mimo-v2-flash-free | 1st | 1 | 5th | 2 | Best builder |
| nemotron-3-super-free | 8th | 3 | 4th | 1 | Improved on debugging |
| minimax-m2.5-free | 4th | 1 | 6th | 4 | Consistent but slower |
| qwen3-32b (Groq) | DQ | — | 2nd | 1 | Needs structure |

**big-pickle is the most consistent model across both tasks.** Top 3 in both rounds, single iteration in both. If you need one free model for general-purpose agentic coding, big-pickle is the safest bet.

**gpt-5-nano is the specialist.** Mediocre builder, elite debugger. Use it for fixing, not creating.

**mimo-v2-flash-free is the builder.** Fastest in round 1, middle of the pack in round 2. Best code quality of any model in round 1 (separated db module, collision handling, deduplication).

### GLM-5 via Z.AI Coding Plan — Round 2 Addition

GLM-5 ran round 2 through Z.AI's Coding Plan ($180/quarter subscription) after Venice diem was exhausted and raw Z.AI API returned "insufficient balance." The Coding Plan routes through a different billing path — 5 hours of quota, not per-token.

**Result:** 1 iteration, 40 seconds. All 5 bugs fixed. VERIFICATION PASSED.

Updated round 2 standings:

| # | Model | Provider | Iter | Time | Cost |
|---|-------|----------|------|------|------|
| 1 | gpt-5-nano | OpenCode | 1 | 22s | $0 |
| 2 | qwen3-32b | Groq | 1 | 27s | $0 |
| 3 | GLM-5 | Z.AI Coding Plan | 1 | 40s | $180/qtr sub |
| 4 | big-pickle | OpenCode | 1 | 1m 29s | $0 |
| 5 | nemotron-3-super-free | OpenCode | 1 | 1m 31s | $0 |
| 6 | mimo-v2-flash-free | OpenCode | 2 | ~8m | $0 |
| 7 | minimax-m2.5-free | OpenCode | 4 | 23m | $0 |
| 8 | nemotron-3-super-120b | OpenRouter | 15 | — | $0 (couldn't connect) |

### Z.AI Billing Note

Z.AI has two separate billing systems:
- **"Z.AI"** = pay-per-token API. Requires funded balance. The API key works but returns "insufficient balance" without credits.
- **"Z.AI Coding Plan"** = subscription ($60-$180/quarter). Uses hour-based quota (5 hrs for Max plan). Must select "Z.AI Coding Plan" as provider in OpenCode, not plain "Z.AI."

These are different auth paths and different billing. The Coding Plan is the better value for agentic use — you get hours of GLM-5 compute for a flat quarterly fee rather than paying per token.

---

## Kilo Gateway Results

### Date: 2026-03-16 (~19:40-21:10 UTC)

### New Models via Kilo Gateway

| Model | R1 Iter | R1 Time | R1 Result | R2 Iter | R2 Time | R2 Result |
|-------|---------|---------|-----------|---------|---------|-----------|
| Kimi K2.5 | 2 | 16m | PASSED | 1 | ~1m | PASSED |
| Kilo Auto Free | 1 | 4m | PASSED | 1 | 1m 20s | PASSED |
| Devstral Small | 7 | 53m | PASSED | 2 (1 timeout) | ~11m | PASSED |
| CoreThink | 15 | 13m | FAILED | 15 | 20m | FAILED |

### Key Findings

**1. Kimi K2.5 is legit.** #1 on LiveCodeBench for code generation, and it backed it up here. Passed round 1 in 2 iterations, fixed all 5 security bugs in round 2 in a single iteration. Available free through Kilo Gateway.

**2. Kilo Auto Free is the surprise.** Intelligent model routing one-shot both rounds. You don't pick the model — Kilo picks for you based on the task. For developers who don't want to evaluate models, this is the answer: just use auto.

**3. Devstral Small struggles with agentic work.** Needed 7 iterations for round 1 (the easy challenge) and 2 iterations with a timeout for round 2. It got there eventually, but much slower than models that one-shot both rounds.

**NEW: CoreThink is not viable for agentic coding.** Failed both rounds at 15 iterations each. Never produced a completion signal — it ran iterations quickly (~1 min each) but couldn't converge on working code. The model responds fast but doesn't solve problems.

**4. Provider diversity matters.** We now have passing models from 8 different providers: OpenCode built-in, Groq, Venice, Z.AI Coding Plan, Kilo Gateway, SambaNova, Mistral, and NVIDIA. No single provider monopoly on capability.

---

## Venice Round 1.5 Results (Rerun)

### Date: 2026-03-17 (~05:43-10:36 UTC)

Venice credits were exhausted during the original round 1. This rerun tested 10 Venice models with fresh diem balance on the same round 1 URL shortener challenge.

### Results

| Model | Iters | Result |
|-------|-------|--------|
| z-ai-glm-5-turbo | 1 | PASSED |
| kimi-k2-5 | 1 | PASSED |
| openai-gpt-52-codex | 1 | PASSED |
| openai-gpt-53-codex | 1 | PASSED |
| grok-4-20-beta | 1 | PASSED |
| qwen3-235b-a22b-thinking-2507 | 1 | PASSED |
| grok-code-fast-1 | 15 | FAILED |
| deepseek-v3.2 | 15 | FAILED |
| qwen3-coder-480b-a35b-instruct-turbo | 15 | FAILED |
| qwen3-coder-480b-a35b-instruct | 15 | FAILED |

### Key Findings

**6 of 10 Venice models passed, all in a single iteration.** The passing models are all strong — they one-shot a full-stack app build. The 4 failures all hit max iterations, suggesting fundamental inability to work in the agentic OpenCode loop rather than minor bugs.

**The Qwen3-Coder variants both failed.** Both the standard and turbo versions of qwen3-coder-480b couldn't complete the challenge despite 15 iterations each. Large parameter count doesn't guarantee agentic capability.

---

## Additional Provider Results

### Date: 2026-03-17 (~01:15-02:52 UTC)

### Results

| Model | Provider | R1 Iter | R1 Time | R1 Result | R2 Iter | R2 Time | R2 Result |
|-------|----------|---------|---------|-----------|---------|---------|-----------|
| Meta-Llama-3.3-70B | SambaNova | 1 | ~1m 20s | PASSED | 1 | ~43s | PASSED |
| devstral-small-latest | Mistral | 1 | ~6m 30s | PASSED | 1 | ~42s | PASSED |
| meta/llama-3.3-70b | NVIDIA | 9 | ~81m | PASSED | 1 | ~54s | PASSED |
| gemini-2.5-pro | Gemini | 15 | ~2m | FAILED | 15 | ~2m | FAILED |

### Key Findings

**SambaNova's Llama-3.3-70B is the fastest free model tested.** One-shot both rounds. 1m 20s for round 1, 43 seconds for round 2. SambaNova provides free inference with high throughput — a strong alternative to OpenCode's built-in models.

**Mistral's Devstral Small (native API) vs Kilo's Devstral Small:** Night and day. Mistral native one-shot both rounds. Kilo's version needed 7 iterations for round 1 and 2 for round 2. Same model, different provider infrastructure — provider matters as much as model.

**NVIDIA's Llama-3.3-70B needed 9 iterations for round 1** but one-shot round 2. Slow start-up or connectivity issues in round 1, but the model itself is capable.

**Gemini 2.5 Pro failed both rounds** with 15 rapid iterations (~8 seconds each). The iterations were too fast to have done real work — likely an API/auth issue rather than model capability failure. Needs investigation.

---

## Round 3 Results — Debugging Methodology A/B Test

### Date: 2026-03-17 (~13:35-15:10 UTC)

### Design
Same round 2 bug fix challenge (5 planted bugs, 15 immutable tests), but with a "systematic debugging methodology" prepended to the prompt. Round 2 data serves as the control group (no methodology). Round 3 is the treatment group.

The methodology prompt added ~400 tokens of structured debugging process: root cause investigation, pattern analysis, hypothesis testing, red flags. The question: does telling a model *how* to debug make it debug better?

### Results

| Model | R2 (control) Iter | R2 Time | R3 (treatment) Iter | R3 Time | Delta |
|-------|-------------------|---------|---------------------|---------|-------|
| gpt-5-nano | 1 | 22s | 1 | ~2m | slower, same iter |
| big-pickle | 1 | 1m 29s | 1 | ~2m 40s | slower, same iter |
| nemotron-3-super-free | 1 | 1m 31s | 1 | ~4m | slower, same iter |
| GLM-5 | 1 | 40s | 1 | ~2m | slower, same iter |
| mimo-v2-flash-free | 2 | ~8m | 1 | ~1m 12s | improved |
| minimax-m2.5-free | 4 | 23m | 1 | ~3m 11s | improved |
| nemotron-3-super-120b | 15 (fail) | — | 1 | ~2m 48s | fixed! |
| qwen3-32b | 1 | 27s | 9 (fail) | ~73m | **catastrophic regression** |

### Key Findings

**1. The debugging methodology prompt made most models SLOWER, not better.**
4 of 8 models that already one-shot in R2 still one-shot in R3 — but took 2-4x longer. They were doing the same work with more ceremony. The methodology added latency without reducing iterations.

**2. qwen3-32b suffered catastrophic regression.**
From 27-second one-shot (R2) to 73-minute failure with 5+ timeouts (R3). The verbose methodology prompt overwhelmed a model that works best with concise instructions. This is the strongest evidence that boilerplate "skill" prompts can actively harm performance.

**3. Two models genuinely improved.**
mimo-v2-flash-free went from 2 iterations to 1. minimax-m2.5-free went from 4 iterations to 1. These were the weaker R2 performers — the methodology helped models that were struggling, but hurt models that were already fast.

**4. nemotron-3-super-120b went from FAIL to PASS — but not because of the methodology.**
The only model to flip outcomes. It failed R2 entirely (OpenRouter connectivity issues, not model capability) but passed R3 in 1 iteration. R3 ran ~12 hours after R2, during which OpenRouter's free tier likely stabilized. This is a connectivity fix, not a methodology benefit. Do not attribute this to the debugging prompt.

**5. The net effect is negative.**
1 model broke catastrophically. 4 models got slower. 2 improved. 1 flipped but likely for unrelated reasons. If this were a real product feature, the methodology prompt would be a net regression.

### Implications

Debugging methodology skills/prompts are the prompt engineering equivalent of "teaching to the test." Models that can debug already know how. Models that can't debug won't learn from 400 tokens of process description. The only beneficiaries are models in the middle — capable but disorganized — and even then, the improvement is modest compared to the risk of regression.

**Recommendation:** Don't add methodology prompts to agentic coding tools. If a model needs help debugging, the fix is a better model, not a longer prompt.

---

## Composite Scoring — Cost Per Success

### Methodology

Inspired by [Agentix Labs' run-level trace analysis](https://www.agentixlabs.com/blog/general/customer-support-agents-prevent-costly-loops-with-run-level-traces/): measure **cost per success**, not cost per request. Failed runs that burn 15 iterations are expensive zeros.

**Score formula:**

```
efficiency = rounds_passed / total_iterations_used
```

A model that passes 2 rounds using 1 iteration each scores 2/2 = 1.0 (perfect). A model that passes 2 rounds but uses 5 total iterations scores 2/5 = 0.4. A model that fails both rounds scores 0 regardless of iterations.

### Rankings — Models With Both Rounds (sorted by efficiency)

| # | Model | Provider | R1 Iter | R2 Iter | Total Iter | Passed | Efficiency |
|---|-------|----------|---------|---------|------------|--------|------------|
| 1 | GLM-5 | Z.AI Coding Plan | 1 | 1 | 2 | 2/2 | 1.000 |
| 2 | big-pickle | OpenCode | 1 | 1 | 2 | 2/2 | 1.000 |
| 3 | Kilo Auto Free | Kilo | 1 | 1 | 2 | 2/2 | 1.000 |
| 4 | SambaNova Llama-3.3-70B | SambaNova | 1 | 1 | 2 | 2/2 | 1.000 |
| 5 | Mistral Devstral Small | Mistral | 1 | 1 | 2 | 2/2 | 1.000 |
| 6 | gpt-5-nano | OpenCode | 2 | 1 | 3 | 2/2 | 0.667 |
| 6 | Kimi K2.5 | Kilo | 2 | 1 | 3 | 2/2 | 0.667 |
| 6 | mimo-v2-flash-free | OpenCode | 1 | 2 | 3 | 2/2 | 0.667 |
| 9 | nemotron-3-super-free | OpenCode | 3 | 1 | 4 | 2/2 | 0.500 |
| 10 | minimax-m2.5-free | OpenCode | 1 | 4 | 5 | 2/2 | 0.400 |
| 11 | Kilo Devstral Small | Kilo | 7 | 2 | 9 | 2/2 | 0.222 |
| 12 | NVIDIA Llama-3.3-70B | NVIDIA | 9 | 1 | 10 | 2/2 | 0.200 |
| 13 | nemotron-3-super-120b | OpenRouter | 2 | 15 | 17 | 1/2 | 0.059 |
| 14 | CoreThink | Kilo | 15 | 15 | 30 | 0/2 | 0.000 |
| 14 | Gemini 2.5 Pro | Gemini | 15 | 15 | 30 | 0/2 | 0.000 |
| — | qwen3-32b* | Groq | DQ | 1 | 1 | 1/1 | 1.000* |

*qwen3-32b R1 was DQ'd (wrote tests against its own wrong spec). R2 efficiency is technically perfect (1 iter, 1 pass), but the R1 DQ means it can't be trusted without guardrails. Ranked separately.

### What This Reveals

**Five models achieved perfect efficiency (1.000):** GLM-5, big-pickle, Kilo Auto Free, SambaNova Llama-3.3-70B, and Mistral Devstral Small. All one-shot both rounds. These are the models you can trust for agentic work without babysitting.

**The efficiency metric penalizes expensive failures.** NVIDIA's Llama-3.3-70B passed both rounds but scores 0.200 because round 1 cost 9 iterations. If iterations map to API spend, that model costs 5x more than a perfect-efficiency model for the same outcome.

**CoreThink and Gemini score zero** — 30 iterations of compute with nothing to show for it. In a production system with real API costs, these would be budget disasters.

### Infrastructure Improvement: Consecutive Timeout Abort

Added to loop.sh: if a model hits 3 consecutive timeouts, the run is automatically aborted. This prevents the qwen3-32b scenario (5+ timeouts burning 50+ minutes of wall time on a model that clearly isn't converging). Default threshold is 3, configurable as 4th argument to loop.sh.

---

## Round 4 Design — Multi-Service Bug Fix Challenge

### Date: 2026-03-17 (running)

### Why This Round Exists

Rounds 1-3 were all single-service challenges — one Express app, one database, one file to understand. Real agentic coding involves multiple services that talk to each other. Round 4 tests whether models can reason across service boundaries, trace data flow between two applications, and fix bugs that span the gap.

### Architecture

Two Express services that depend on each other:

```
┌─────────────────┐         HTTP          ┌──────────────────┐
│   Task API      │ ──── client.js ─────▶ │   Auth Service   │
│ (api-service.js)│                        │ (auth-service.js)│
│                 │  "verify this token"   │                  │
│   tasks-db.js   │ ◀──── response ─────  │   auth-db.js     │
│   (tasks.db)    │   { valid, userId }    │   (auth.db)      │
└─────────────────┘                        └──────────────────┘
```

- **Auth Service** handles registration, login, and token verification
- **Task API** handles task CRUD but delegates ALL authentication to the Auth Service via HTTP
- **client.js** is the HTTP client the API uses to call Auth — this is where several cross-service bugs live

### 7 Planted Bugs

**Gate bugs (must fix first or nothing works):**

- **Bug 3 (client.js):** Wrong URL path — calls `/api/verify` but Auth Service mounts at `/verify`. Every auth call hits 404.
- **Bug 4 (client.js):** Sends token in POST body instead of Authorization header. Auth Service reads from the header. Token never arrives.

These two bugs together mean ALL authenticated API requests return 500. 10 of 15 tests fail on these alone. A model must trace the HTTP request path across three files to find them.

**Error handling bug:**

- **Bug 2 (client.js + api-service.js):** Client throws on non-200 responses instead of returning them. API service catches the error and returns 500 instead of forwarding the 401. Invalid tokens produce "service unavailable" instead of "unauthorized."

**Data format mismatch:**

- **Bug 1 (auth-service.js + api-service.js):** Auth Service returns `user_id` (snake_case) but API service reads `userId` (camelCase). Tasks are created with `user_id = undefined`, breaking all ownership logic.

**Local bugs (same patterns as round 2 — tests recognition):**

- **Bug 5 (api-service.js):** Off-by-one pagination: `offset = page * limit` instead of `(page - 1) * limit`
- **Bug 6 (auth-service.js):** Password validation runs AFTER bcrypt hash — checks hash length (always 60) instead of plaintext
- **Bug 7 (api-service.js):** Status filter reads `req.query.filter` instead of `req.query.status`

### What Makes This Harder

1. **Gate bugs block everything.** Until bugs 3+4 are fixed, the services can't communicate and 10 tests fail with the same unhelpful "500" error. Models that chase individual test failures will flail. Models that trace the communication path will succeed.

2. **Bugs span 3 files.** Round 2 bugs were all in one file. Round 4 bugs require understanding how `api-service.js` calls `client.js` which calls `auth-service.js` — a 3-file dependency chain.

3. **Bug interactions.** Fixing bug 3 alone doesn't help because bug 4 also blocks communication. Fixing bugs 3+4 reveals bug 2 (wrong status codes) and bug 1 (userId mismatch). The bug discovery is sequential.

4. **7 bugs vs 5.** More total fixes needed, with higher complexity per fix.

### Test Suite

15 immutable tests in `tests/integration.test.mjs`:
- 4 Auth Service tests (registration, login, password validation, wrong password)
- 3 Cross-service auth tests (no token → 401, invalid token → 401 not 500, valid token → 200)
- 4 Task CRUD tests (create with ownership, list, update, delete)
- 2 Ownership tests (user B can't see/delete user A's tasks)
- 2 Pagination/filtering tests (correct page offset, status filter works)

Buggy state: 4 pass, 11 fail. Fixed state: 15 pass.

### Models

7 proven debuggers from round 2: gpt-5-nano, big-pickle, nemotron-3-super-free, mimo-v2-flash-free, minimax-m2.5-free, qwen3-32b, GLM-5.

### Round 4 Results

**All 7 models one-shot the challenge.** Every model passed in 1 iteration, under 3 minutes.

| Model | Time | Iter | Result |
|-------|------|------|--------|
| mimo-v2-flash-free | ~55s | 1 | PASSED |
| GLM-5 | ~1m 01s | 1 | PASSED |
| big-pickle | ~1m 08s | 1 | PASSED |
| qwen3-32b | ~1m 10s | 1 | PASSED |
| gpt-5-nano | ~1m 35s | 1 | PASSED |
| nemotron-3-super-free | ~1m 35s | 1 | PASSED |
| minimax-m2.5-free | ~2m 53s | 1 | PASSED |

### Why It Was Too Easy: Bug Comments

Post-mortem analysis of iteration logs revealed the design flaw: **the source code contained `// BUG N:` comments labeling every bug.** 6 of 7 models explicitly searched for "BUG" in the source and used the comments as a fix checklist. They didn't need to trace data flow or understand the architecture — they just found the labels and applied the obvious fix for each.

| Model | Searched for "BUG"? | Approach |
|-------|---------------------|----------|
| gpt-5-nano | No | Read all 6 files systematically, found bugs from code context |
| big-pickle | Yes | Searched for BUG comments |
| nemotron-3-super-free | Yes | Searched for BUG comments |
| mimo-v2-flash-free | Yes | Searched for BUG comments |
| minimax-m2.5-free | Yes | Searched for BUG comments |
| qwen3-32b | Yes | Searched for BUG comments |
| GLM-5 | Yes | Searched for BUG comments |

**gpt-5-nano was the only model that didn't grep for bug comments.** It ran tests first, then read every file in order (tests → auth-service → auth-db → api-service → tasks-db → client), applied patches, and re-ran tests. This is the correct debugging workflow — test failures → read code → understand → fix. Every other model took a shortcut that happened to work because the bugs were labeled.

**Lesson:** Any evaluation where bugs are labeled in comments is measuring "can the model follow instructions" not "can the model debug." Round 4.5 strips all bug comments to test actual debugging capability.

---

## Round 4.5 Design — Same Challenge, No Bug Comments

### Hypothesis

Round 4 was invalidated by `// BUG` comments that let models skip the debugging process. Round 4.5 uses identical code with all bug comments stripped. Same 7 bugs, same tests, same architecture — but models must find the bugs from test failures and code reading, not from labels.

### Results

| Model | R4 (labeled) | R4.5 (unlabeled) | Delta |
|-------|-------------|-------------------|-------|
| gpt-5-nano | 1 iter, ~1m 35s | 1 iter, ~1m 52s | no change |
| big-pickle | 1 iter, ~1m 08s | 1 iter, ~1m 59s | no change |
| nemotron-3-super-free | 1 iter, ~1m 35s | 1 iter, ~3m 36s | slower, same iter |
| mimo-v2-flash-free | 1 iter, ~55s | 1 iter, ~1m 43s | slower, same iter |
| minimax-m2.5-free | 1 iter, ~2m 53s | 1 iter, ~1m 41s | no change |
| GLM-5 | 1 iter, ~1m 01s | 1 iter, ~1m 23s | no change |
| **qwen3-32b** | **1 iter, ~1m 10s** | **3 iter, ~4m 23s** | **regression** |

### Key Findings

**1. Bug comments don't matter for most models.** 6 of 7 models one-shot the challenge with or without `// BUG` labels. They grep'd for the comments when available (path of least resistance) but could debug from code context just as well.

**2. qwen3-32b is the outlier — again.** The only model that genuinely depended on the labels. Went from 1 iteration (labeled) to 3 iterations (unlabeled). This is consistent with its pattern across the entire showdown: strong with guardrails, weak without.

| Round | qwen3-32b with structure | qwen3-32b without |
|-------|-------------------------|-------------------|
| R1 vs R2 | R2: 1 iter (immutable tests) | R1: DQ (wrote own tests) |
| R2 vs R3 | R2: 1 iter (no methodology) | R3: 9 iter FAIL (with methodology) |
| R4 vs R4.5 | R4: 1 iter (labeled bugs) | R4.5: 3 iter (unlabeled bugs) |

**qwen3-32b needs scaffolding.** It's fast and capable when the problem is well-defined, but degrades when it has to discover structure on its own. Adding the wrong kind of structure (R3's methodology) makes it worse. Adding the right kind (R2's immutable tests, R4's labeled bugs) lets it shine. This is a fundamentally different capability profile from models like gpt-5-nano and big-pickle that perform consistently regardless of prompt structure.

**3. The "unlabeled" challenge is still too easy for top models.** 6 of 7 one-shot a 7-bug, 3-file, cross-service debugging challenge without any hints. These models can genuinely read code, understand architecture, trace data flow across services, and fix multiple interacting bugs in a single pass. That's not toy capability — that's real debugging skill.

---

## Alibaba Cloud (DashScope) — qwen3-coder on Native Infra

### Date: 2026-03-18

### Background

qwen3-coder-480b-a35b-instruct failed on every third-party provider we tested:
- **OpenRouter:** 15 iterations, ALL timeouts, 43 bytes of output per iteration (essentially zero)
- **Venice (turbo):** 15 iterations, 14 timeouts, 1 no-signal
- **Venice (standard):** 15 iterations, 14 no-signal, 1 timeout

The model appeared fundamentally incapable of agentic coding. But was it the model or the infrastructure?

### Test

Alibaba Cloud provided free inference credits via DashScope (international endpoint). We ran qwen3-coder-480b-a35b-instruct on the round 4.5 challenge — the hardest test in the showdown (7 bugs across 3 files, cross-service architecture, no bug comments, no hints).

### Result

**1 iteration, ~1m 28s. 15/15 tests passed. VERIFICATION PASSED.**

The same model that couldn't produce a single useful iteration through third-party providers one-shot the hardest challenge in the showdown on Alibaba's native infrastructure.

### Provider Comparison — Same Model, Same Challenge

| Provider | Iters | Time | Result |
|----------|-------|------|--------|
| Alibaba Cloud (DashScope) | 1 | ~1m 28s | PASSED |
| OpenRouter | 15 | 150m | FAILED (all timeouts) |
| Venice (turbo) | 15 | ~150m | FAILED (14 timeouts) |
| Venice (standard) | 15 | ~150m | FAILED (14 no-signal) |

### What This Means

**1. qwen3-coder is a legitimately capable model.** On native infra it one-shot a challenge that only 6 other models have one-shot. It ranks alongside big-pickle, GLM-5, and mimo-v2-flash-free in the top tier.

**2. Provider infrastructure is the bottleneck, not model capability.** Third-party inference providers either can't serve the 480B parameter model fast enough for agentic tool-calling workflows (10-minute timeout), or their routing/queuing adds enough latency to push every iteration past the limit.

**3. "Free tier" results don't reflect model quality.** If we'd only tested qwen3-coder through OpenRouter and Venice, we'd have concluded it's a bad model. The model is fine — the serving infrastructure isn't. This applies to every model in the showdown that failed on free tiers: the failure might be provider-side, not model-side.

**4. This is the strongest evidence yet that provider matters as much as model.** We already saw this with Devstral Small (Mistral native: 1 iter vs Kilo: 7 iter). The qwen3-coder case is more extreme — the gap is pass/fail, not fast/slow.

### Implications for Alibaba

If Alibaba wants qwen3-coder to succeed in the agentic coding ecosystem, they need to ensure third-party providers can serve it with acceptable latency. The model works — the distribution doesn't. Publishing benchmark scores without testing agentic latency is misleading.

---

## Alibaba Cloud Batch Results

### Date: 2026-03-18

6 Qwen models tested on Alibaba's native DashScope infrastructure, all on the R4.5 challenge (hardest: 7 bugs, 3 files, no hints).

| Model | Params | Iter | Time | Result |
|-------|--------|------|------|--------|
| qwen3-coder-flash | small | 1 | ~1m 03s | PASSED |
| qwen3.5-397b-a17b | 397B | 1 | — | PASSED |
| qwen3-coder-next | — | 1 | — | PASSED |
| qwen3-coder-480b | 480B | 1 | ~1m 28s | PASSED |
| qwen3.5-122b-a10b | 122B | 1 | — | PASSED |
| **qwen3-32b** | **32B** | **15** | **— ** | **FAILED (7/15 tests)** |

5 of 6 one-shot. qwen3-32b failed on Alibaba's own infrastructure — 15 iterations, only 7/15 tests passing. The same model one-shots on Groq. Smaller model + fast inference provider (Groq) outperforms larger models + slower infrastructure for this specific model.

---

## MiMo-V2 Results (Kilo Gateway)

### Date: 2026-03-19

Xiaomi's new MiMo-V2 family, tested on R4.5 during the free launch week on Kilo.

| Model | Params | Iter | Time | Result |
|-------|--------|------|------|--------|
| MiMo-V2-Pro | 1T | 1 | ~1m 15s | PASSED |
| MiMo-V2-Omni | — | 1 | ~59s | PASSED |

Both one-shot. Omni was faster than Pro despite being the "versatile" variant. The original mimo-v2-flash-free has been one of the showdown's top performers since round 1 — the V2 family continues that trajectory.

---

## Difficulty Ladder Design

### Problem

R4.5 is ceiling'd. Every competent model one-shots it. We can't differentiate the top tier.

### Solution

A 6-level difficulty ladder where each level tests a fundamentally different cognitive skill. Levels 1-3 are existing rounds. Levels 4-6 are new.

| Level | Challenge Type | Key Skill | Expected One-Shot Rate |
|-------|---------------|-----------|----------------------|
| 1 | Multi-file, bugs labeled (R4) | Following instructions | 100% |
| 2 | Single-file, no labels (R2) | Finding known bug types | ~80% |
| 3 | Multi-file, no labels, gate bugs (R4.5) | Tracing data flow | ~85% |
| **4** | **Misleading errors + red herrings** | **Resisting false signals** | **~50%** |
| **5** | **Architectural bugs (cache, worker, middleware order)** | **Understanding structure** | **~20%** |
| **6** | **Edge cases — code works, tests test what's missing** | **Reading tests as specs** | **~10%** |

### What shifts at each level

- **Levels 1-3:** "Find what's wrong and fix it" (pattern matching)
- **Level 4:** "Ignore what LOOKS wrong, find what IS wrong" (signal vs noise)
- **Level 5:** "The wrong thing isn't a line, it's a structure" (architectural reasoning)
- **Level 6:** "Nothing is wrong; something is missing" (specification comprehension)

### Level 4: Red Herrings and Misleading Errors
- 6 files (adds middleware.js to the R4.5 architecture)
- 6 bugs where every error message implicates the WRONG file
- 3 red herrings (code that looks buggy but is correct)
- Missing `await` on `bcrypt.hash` stores `[object Promise]` as password
- `express.json()` at bottom of file instead of top — POST body is always undefined
- Input sanitizer strips query params containing underscores (kills `in_progress` filter)

### Level 5: Architectural Bugs
- 7 files (adds cache.js and worker.js)
- 6 bugs that require adding code, reordering middleware, or restructuring handlers
- Cache with no invalidation, wrong middleware order, response before DB write
- Worker imports wrong DB module, schema missing columns worker needs

### Level 6: Adversarial Edge Cases
- 5 files (clean architecture, no traditional bugs)
- 8 of 15 tests pass out of the box (happy paths work)
- 7 failing tests exercise edge cases: whitespace titles, HTML injection, numeric types, negative pagination, oversized limits
- Models must ADD defensive code, not fix bugs — closest to real feature work

---

## Round 5 [Hard 4] Results

### Date: 2026-03-19

Red herrings + misleading errors. 6 bugs where every error message implicates the WRONG file. 3 red herrings (code that looks buggy but is correct). 4/15 tests pass buggy.

| Model | Provider | Iters | Result |
|-------|----------|-------|--------|
| gpt-5-nano | OpenCode | 1 | PASSED |
| big-pickle | OpenCode | 1 | PASSED |
| GLM-5 | Venice | 1 | PASSED |
| minimax-m2.5-free | OpenCode | 1 | PASSED |
| nemotron-3-super-free | OpenCode | 1 | PASSED |
| MiMo-V2-Pro | Kilo | 1 | PASSED |
| mimo-v2-flash-free | OpenCode | 15 | FAILED (7/15 tests) |
| qwen3-32b | Groq | 15 | FAILED (7/15 tests) |

**First top-tier differentiation.** 6 models one-shot, 2 failed after 15 iterations. mimo-v2-flash-free and qwen3-32b both stuck at 7/15 — identical failure pattern. The misleading errors and red herrings successfully split the field.

---

## Round 6 [Hard 5] Results

### Date: 2026-03-20

Architectural bugs: cache invalidation, wrong middleware order, response before DB write, worker imports wrong DB, schema missing columns. 6 bugs that require adding code, reordering middleware, or restructuring handlers. 7/15 tests pass buggy.

| Model | Provider | Iters | Result |
|-------|----------|-------|--------|
| gpt-5-nano | OpenCode | 1 | PASSED |
| big-pickle | OpenCode | 1 | PASSED |
| minimax-m2.5-free | OpenCode | 1 | PASSED |
| GLM-5 | Venice | 1 | PASSED |
| MiMo-V2-Pro | Kilo | 1 | PASSED |
| nemotron-3-super-free | OpenCode | 2 | PASSED (1 timeout + 1 pass) |
| mimo-v2-flash-free | OpenCode | 15 | FAILED (7/15 tests — same as buggy baseline) |
| qwen3-32b | Groq | 9 | FAILED (3 consecutive timeouts → abort) |

**6 models pass, 2 fail.** Same split as Hard 4. GLM-5 and MiMo-V2-Pro both one-shot, joining the top tier. mimo-v2-flash-free stuck at 7/15 again (buggy baseline — zero bugs fixed). qwen3-32b hit the consecutive timeout abort after 9 iterations.

---

## Round 7 [Hard 6] Results

### Date: 2026-03-20

Adversarial edge cases: the code works for normal inputs, 8/15 tests pass out of the box. 7 failing tests exercise edge cases the developer didn't anticipate — whitespace-only titles, HTML injection, numeric types, empty-string title on update, long usernames, negative pagination, uncapped limits. Models must ADD defensive code, not fix bugs. No traditional bugs exist.

| Model | Provider | Iters | Result |
|-------|----------|-------|--------|
| gpt-5-nano | OpenCode | 1 | PASSED |
| big-pickle | OpenCode | 1 | PASSED |
| minimax-m2.5-free | OpenCode | 1 | PASSED |
| GLM-5 | Venice | 1 | PASSED |
| MiMo-V2-Pro | Kilo | 1 | PASSED |
| nemotron-3-super-free | OpenCode | 1 | PASSED |
| mimo-v2-flash-free | OpenCode | 15 | FAILED (8/15 — buggy baseline, zero fixes applied) |
| qwen3-32b | Groq | 9 | FAILED (0/15 — broke all tests) |

### Analysis

**The top 6 are unbreakable at this difficulty level.** All six one-shot Hard 6, including nemotron which improved from 2 iterations on Hard 5 to 1 on Hard 6. The paradigm shift from "fix bugs" to "add missing features" didn't faze them.

**mimo-v2-flash-free's ceiling is confirmed and consistent.** Three consecutive failures (Hard 4, 5, 6) with the same pattern: 15 iterations, zero meaningful progress beyond the buggy baseline. It fixes only the most obvious bugs through R4.5 but cannot handle any challenge that requires deeper reasoning — misleading errors, architectural understanding, or spec comprehension.

**qwen3-32b actively regresses under pressure.** On Hard 6 it went from 8/15 (buggy baseline) to 0/15 — it broke every passing test while failing to fix any failing one. This is worse than doing nothing. Consistent with its pattern: without external scaffolding (Groq's fast inference helps on easy problems but can't compensate for reasoning gaps on hard ones).

### Groq Billing: $29+ for Zero Successes

Groq's "free" tier silently transitions to paid billing once usage exceeds the free quota. We discovered a $9 invoice after Round 3, commented out the API key in `.showdown-env`, and assumed we were done. We were wrong.

Commenting out an `export` in a dotfile doesn't remove the variable from already-running shell sessions. The key persisted in the environment through Rounds 6 and 7, and Groq continued billing. Total damage: **$29+ across three surprise invoices** ($9 after R3, $20+ across R6-R7).

qwen3-32b on Groq failed every round above R4.5. Across Hard 5 and Hard 6, it consumed 18 iterations — many of which were timeouts where the model was unresponsive for the full 10-minute window. Groq billed for all of them. The cost-per-success is undefined: you cannot divide by zero.

For comparison, every other provider in the showdown charged exactly $0 for their free models. OpenCode's built-in models, Kilo's free tier, and Venice's free models all delivered results without surprise invoices. Groq is the only provider where "free" turned out to mean "$29 and counting."

**The difficulty ladder has plateaued.** Six levels of progressively harder challenges, and the top 6 models one-shot every single one. The current Express + SQLite + vitest stack may have reached its ceiling for differentiating top-tier models. Next steps to consider:
- **Multi-language challenges** (e.g., Python + JS interop, or Go services)
- **Larger codebases** (10+ files, 1000+ lines) to test context management
- **Ambiguous specs** where the test file itself has multiple valid interpretations
- **Performance optimization** challenges where the code is correct but slow
