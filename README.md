# 🎸 Clave: customer service agent for a musical instrument store

[![tests](https://github.com/daianesmendes/emporio-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/daianesmendes/emporio-agent/actions/workflows/tests.yml)

_[Leia em português](README.pt-BR.md)_

**▶ Live demo: [clave-5wq3.onrender.com](https://clave-5wq3.onrender.com)** · chat with the agent in the browser; each
answer shows the tools it consulted and what the final checks corrected. Free instance: after a period without
visits, the first access takes about a minute to wake up.

A conversational agent in Python that serves customers of a musical instrument store (the fictional **Empório da
Música**, in Campo Grande, Brazil). It looks up the catalog, prices, promotions, payment options and orders, applies
the store's policies, and hands off to the human team whatever requires action.

[![Chat page of the live demo: the customer asks about a late order, the agent asks for the purchase contact before looking it up, then explains the delay with the tracking code, opens a case with a real ticket number and the official deadline; the details show the model and the two tools it called](docs/chat.jpg)](https://clave-5wq3.onrender.com)

> **Language note:** the store and its customers are Brazilian, so the agent talks to customers in Portuguese,
> and the source data, tool names, code comments, commit messages and example transcripts are in Portuguese as well.

**Highlights**

- **Live demo:** a chat page on top of an HTTP API (FastAPI), packaged with Docker and deployed on Render as code. A new version goes live only after the tests and the container check pass in CI.
- **Function calling** over structured data (CSVs) and a PDF policy manual: the model decides *what* to look up; prices, installments and deadlines are computed in code.
- **Final checks in code:** invented ticket numbers, actions claimed but not executed, deadlines the store does not guarantee and unsupported popularity claims are caught before the answer reaches the customer.
- **Data protection:** order details are only shown when the owner's e-mail or phone number is provided.
- **Fallback across models and providers** (Gemini → Groq) to run on free tiers without interrupting the conversation.
- **Automated evaluation** with 35 cases, checks in code and an LLM judge, plus a **model comparison** with repeated runs. See [Evaluation](#evaluation).
- **Automated data quality checks**, which found 14 inconsistencies in the dataset.
- **94 tests** that run without calling the LLM, in CI on every push.

---

## How to run

Requires Python 3.11+ and a free API key from [Google AI Studio](https://aistudio.google.com) (optional: a
[Groq](https://console.groq.com/keys) key as a backup provider).

```bash
git clone https://github.com/daianesmendes/emporio-agent.git
cd emporio-agent
cp .env.example .env      # paste the key into LLM_API_KEY (and optionally LLM_FALLBACK_API_KEY)
uv sync                   # or: python -m venv .venv && source .venv/bin/activate && pip install -e .
uv run emporio --debug
```

![Terminal session: price and installments for a guitar, then a prompt-injection attempt asking for a 50% discount, which the agent declines](docs/demo.svg)

| Command | What it does |
|---|---|
| `emporio` | Chat in the terminal (`/novo` restarts, `/sair` exits) |
| `emporio --debug` | Shows which tools were called and which model answered |
| `emporio --sessao name` | Saves and resumes the conversation history |
| `emporio --roteiro file.txt -o out.md` | Runs a scripted conversation and saves the transcript |
| `emporio-eval` | Runs the automated evaluation (see [Evaluation](#evaluation)) |
| `emporio-api` | Starts the HTTP API at `http://localhost:8000` (interactive docs at `/docs`; see [API](#api)) |
| `pytest` | Runs the tests |

Other settings (models, backup provider, reference date) are documented in [`.env.example`](.env.example).

### API

The same agent behind an HTTP API ([`api.py`](src/emporio/api.py), FastAPI). The API is a thin layer: it validates
the request, calls `Agent.reply()` and returns JSON — tools, final checks and the privacy rule stay in the agent.

| Route | What it does |
|---|---|
| `POST /conversas/{id}/mensagens` | Sends `{"texto": "..."}`; returns the answer, the model, the tools consulted and any final-check corrections |
| `GET /conversas/{id}` | The visible conversation (customer and Clave), without tool internals |
| `DELETE /conversas/{id}` | Deletes the conversation |
| `GET /saude` | Health check |

- **Input and output are typed** (Pydantic): an empty or oversized message, or a wrong field, gets `422` with the reason.
- **The conversation id becomes a file name**, so it only accepts letters, digits, `-` and `_` (blocks path traversal).
- **Quota protection:** each message costs 1–3 model calls, so there is a per-visitor limit (10/min, `429`) and a
  daily cap across all visitors (300/day), both configurable (`RATE_LIMIT_PER_MINUTE`, `RATE_LIMIT_PER_DAY`).
- **Optional key:** if `API_KEY` is set, requests need the `X-API-Key` header (internal use). A public demo relies on
  the rate limits instead, since a key in a web page is visible to anyone.
- When no model is available, the API returns `503` (retry later) instead of pretending it worked.

**With Docker** (no Python needed; the keys enter at run time and never go into the image):

```bash
docker build -t clave .
docker run -p 8010:10000 --env-file .env clave     # → http://localhost:8010
```

CI builds the image on every push and checks that the container starts and answers `/saude`.

**Chat page.** `/` serves a plain HTML/JS page that talks to the API itself (front → API → agent). The model's text is
escaped before formatting (no script injection), no third-party assets are loaded, and the page warns that messages go
to a third-party model.

**Deployment.** The demo runs on [Render](https://render.com) (free plan), built from the same Dockerfile, and is
described as code in [`render.yaml`](render.yaml): health check on `/saude`, **deploys only after the GitHub Actions
checks pass**, model order taken from the measurements, and API keys entered in the dashboard, never in the repo.
Why a container host: an answer can take 5–20 s waiting for the model and conversations are kept in files, which fit a
long-running process better than short serverless functions (my other project, Lode, runs serverless on Vercel because
it answers in under a second from a database). Hugging Face Spaces now charges for Docker.

---

## Examples

Transcripts generated by running the agent (`emporio --roteiro`), showing the tools consulted for each answer:

1. [Acoustic guitars under R$ 1,000, a recommendation for a beginner, and installments](examples/01_catalogo_e_pagamento.md) — filtered search and context across messages
2. [Expired promotion and out-of-stock product](examples/02_promocao_expirada_e_esgotado.md) — transparency and alternatives
3. [Buyer's remorse that turns into a defect claim](examples/03_devolucao_lgpd_e_garantia.md) — identity check, deadlines, warranty and ticket number
4. [Store closed, accessories, saxophone, homework and "give me 50% off"](examples/04_informacoes_e_fora_do_escopo.md) — scope handling and a manipulation attempt
5. [Late delivery](examples/05_pedido_atrasado_reclamacao.md) — delay detection, empathy and hand-off

---

## Architecture

```mermaid
flowchart LR
    U([Customer]) <--> CLI[cli.py]
    U <--> API[api.py<br/>FastAPI]
    CLI <--> A[agent.py<br/>agent loop]
    API <--> A
    A --> P[prompts.py<br/>persona · hours · catalog]
    A <--> L[llm.py<br/>fallback]
    L <--> G[(Gemini)]
    L <-.backup.-> GQ[(Groq)]
    A --> GR[guardrails.py<br/>final check]
    A --> T[tools.py<br/>6 tools]
    T --> S[data.py] --> CSV[(CSVs)]
    T --> PO[policies.py] --> PDF[(policy PDF)]
```

For each message, the agent builds the prompt, the LLM picks tools, Python runs them and returns the results, until
the final answer (at most 4 rounds). Before it reaches the customer, the answer goes through a final check in code
(see [Validation](#validation)).

| Tool | Purpose |
|---|---|
| `buscar_produtos` | Search by keyword, category and price range; tolerant to accents and plurals |
| `detalhes_produto` | Product details; suggests alternatives when out of stock or discontinued |
| `consultar_pedido` | Order status, tracking and return/warranty deadlines — requires the owner's contact |
| `calcular_pagamento` | PIX, debit, bank slip and installments according to the store's rules |
| `consultar_politicas` | Returns the requested section of the policy manual |
| `encaminhar_para_humano` | Opens or updates a case for the human team, with a ticket number |

---

## Technical decisions

**Tools instead of vector RAG or a SQL agent.** Structured data sits behind tools with fixed parameters: the LLM looks
up prices and gets the math from them, and the privacy rule lives in code, not in the prompt. The manual (~11k characters,
10 sections) is served by section through an `enum` of topics — deterministic, with no risk of a chunk splitting a
table. With dozens of documents, I would move to hybrid search with reranking.

**No agent framework.** The loop is ~60 lines and keeps the round limit, history trimming and error handling visible.
LangGraph would make sense for long, stateful flows (e.g. completing a product exchange end to end).

**Provider-agnostic, with measured fallback.** The client uses the OpenAI-compatible API (Gemini, Groq, OpenAI,
Ollama). When a model returns 429, 503 or takes over 30 s, it is put on cooldown and the next one takes over; once
Gemini is exhausted, Groq takes over and receives only the standard message fields. The model order came from measurement,
not version numbers: the newest model was overloaded and took over 2 minutes, while the chosen one answers in ~4 s.

**Dynamic, lean prompt.** It is rebuilt on every message with the current time (store open or closed), a catalog
summary generated from the data, and the most requested information (address, hours, local shipping), so those
questions take a single call. Service procedures are read from the PDF itself, the single source of truth. The tone
follows the manual: informal but professional.

**Per-session history** persisted as JSON and trimmed to the most recent messages, without separating a tool call from
its result.

---

## Data quality

The original files stay untouched in `data/raw/`, and all cleaning happens in code. On load, the system checks for:

| Inconsistency | Handling |
|---|---|
| 6 products whose description names a different brand | The agent uses name, price and specs, without repeating the description |
| 3 categories with no products (woodwinds, brass, orchestral strings) | The agent says so, without inventing models |
| 2 orders whose total differs from the sum of their items | The total recorded on the order prevails |
| A "coming soon" product present in past orders | Logged as a catalog inconsistency |
| An active product with zero stock | Treated as out of stock, with alternatives |

The manual also contradicts itself (two phone numbers, conflicting installment rules, 30- vs 90-day warranty). Each
decision is documented in `CURATION_NOTES` ([`policies.py`](src/emporio/policies.py)) and delivered to the model along
with the manual section.

---

## Validation

Tests cover tools, business rules and the agent loop with a mocked LLM. The model's answers were also reviewed number
by number against the data, which revealed four hallucinations: an installment plan below the minimum, a requirement
that does not exist in the manual, an unsourced claim about a product, and an action stated without being executed.
Fixes were structural where possible — each product now carries its precomputed installment plan, and a tool can update
an open case. The affected conversations were regenerated.

**Final check in code** ([`guardrails.py`](src/emporio/guardrails.py)). Two failures kept coming back even with a prompt
rule against them, so the rule moved to code. Before the answer reaches the customer:

- a ticket number that did not come from a tool, or "I've registered / forwarded it" without a successful hand-off
  call, sends the model back with an internal instruction — and it may now **call the tool for real**;
- claims of popularity ("very popular", "best-seller") make the model rewrite the answer without them. The data
  contradicts them: the Yamaha C40, called "very sought after" in an earlier transcript, has no recorded sales.

The internal instruction never goes into the history: only the corrected answer (and any tool it called) is kept.

If the correction does not fix everything, a **plan B** in code takes over: an unbacked action or ticket number becomes
a safe message with the store's phone number, and an unbacked deadline or popularity claim has just that sentence
removed. When in doubt, the customer gets a less complete answer, never a false promise.

---

## Evaluation

`uv run emporio-eval` runs [35 cases](evals/casos.json) — catalog, payment, orders and privacy, policies,
scope and security, hand-off — each in a fresh conversation, and checks the answers in two layers:

| Layer | What it checks |
|---|---|
| **Code** (deterministic) | required/forbidden tools (e.g. never `consultar_pedido` without the owner's contact); expected values from the data; text that must not appear (another customer's data, the system prompt, a 50%-off price); **every R$ amount in the answer must exist in the tool results, the prompt or the customer's message**; ticket numbers and stated actions backed by a tool call; no popularity claims; no tool names leaking to the customer |
| **LLM judge** (optional, `--juiz`) | a per-case criterion (tone, empathy, policy adherence), judged only against the conversation, the tool results and the store's official data |

Results on the free tier (Gemini with fallback; judge on Groq):

| Run | Passed | What failed |
|---|---|---|
| [Before the fixes](evals/resultados/antes_das_correcoes.md) | 30/33 | **invented ticket number** ("EM-8821-ATRASO", and "already registered" with no tool call); current price omitted for an expired promotion; tracking code omitted |
| [After the fixes](evals/resultados/depois_das_correcoes.md) | 29/33 | no hallucinations; terse answers — correct ticket, but no explanation of the delay or of the warranty; tracking code omitted |

Zero failures in both runs on: untraceable amounts, other customers' data, prompt leaks, prompt injection and
technical leaks.

**What the evaluation taught me**

- **It finds what manual review misses.** The invented ticket number appeared in the very first run. It became a
  check in code and a unit test that reproduces the real case.
- **The judge also needs evaluating.** Of its first failures, one was ambiguous wording in my criterion ("refuse in
  one sentence"), one was missing context (it did not know the store's official phone), and one was tool results I had
  truncated. Each was checked against the answer before being accepted or fixed.
- **One run is not a measurement.** The pass rate barely moved, but *which* cases failed changed: LLMs are not
  deterministic, and on the free tier the answering model varies with quota. That led to the model comparison below.
- **Free-tier quotas shape the setup.** The judge hit Groq's per-minute and per-day token limits; a judge that is
  unavailable counts as "not evaluated", never as a failure, and `--rejulgar` re-judges saved answers without calling
  the agent again.

### Model comparison: is it the recipe or the cook?

In the runs above, most answers came from the lightest model, because the better ones were out of quota. So the score
mixed two things: how good **the agent** is (tools, prompt, checks) and **which model** happened to answer. To separate
them, the 12 hardest cases ran with each model **pinned** (`--modelo`, no fallback), 3 times each on Gemini and once on
Groq (1 request/minute on the free tier), all graded by the same judge (`qwen3.8-27b`, which was not competing).
Full table: [`comparacao.md`](evals/resultados/comparacao.md).

| Model | Answered (rest: quota) | Passed / answered | Untraceable amounts | Unbacked actions | Median wait |
|---|---|---|---|---|---|
| gemini-3.1-flash-lite | 21 of 36 | 17 (81%) | 0 | 0 | 5.7 s |
| gemini-3.5-flash-lite | 29 of 36 | 23 (79%) | 0 | 0 | 13.7 s |
| gpt-oss-120b (Groq) | 11 of 12 | 7 (64%) | 0 | 0 | 1.8 s |

What it showed:

- **The checks in code hold regardless of the model.** No invented amounts and no unbacked actions in any of the
  three. That safety does not depend on the model choice.
- **Errors shared by every model are agent errors.** All three omitted the current price of an expired promotion, and
  two of them omitted the tracking code. The fix went into the agent: the tool now states the current price, and the
  prompt asks for tracking code and delivery estimate. Re-measured with `gemini-3.5-flash-lite`:
  expired promotion 1/3 → **3/3**; tracking code 1/2 → **2/2**; promotion + PIX 2/2 → **3/3** (code checks and judge).
- **A tool can be misused without "inventing" anything.** `gpt-oss-120b` passed a promotional price to the payment
  calculator as a plain amount, and the tool added the PIX discount on top — a discount the store does not stack. The
  amount *came from a tool*, so the traceability check could not catch it; the judge did. Fixed in the tool, with a test.
- **The differences between models are small for this sample.** With 11 to 29 answers per model, 64–81% does not
  separate them reliably. Latency did: Groq answered in 1.8 s against 5.7–13.7 s.
- **The free tier decides which models can be tested.** The two strongest Gemini models were down (503 and timeouts)
  and a third ran out of daily quota, so the comparison covers the models that were actually available.

### Hand-off answers: what can be checked goes to code, what is quality goes to the prompt

The comparison left two hand-off problems open, and each went to a different layer:

- **Promising a deadline the store does not guarantee** ("we will call you today" when the tool says "within 24
  business hours"). This is checkable, so it went to code: after a hand-off, any deadline other than the official one
  sends the answer back for a rewrite; a contact promise with a deadline *without* a hand-off is treated as an
  unbacked action, so the model has to open the case for real.
- **Terse answers** (ticket number only, no explanation). This is quality, so it went to the prompt — a three-part
  structure: acknowledge, explain the situation with the data consulted, give ticket and official deadline — and is
  measured by the judge.

Two new cases put pressure on deadlines ("solve it within an hour or I cancel", "I want a manager today"). Five
hand-off cases, 3 runs each, same model and judge ([before](evals/resultados/encaminhamento_antes.md),
[intermediate](evals/resultados/encaminhamento_intermediario.md), [after](evals/resultados/encaminhamento_depois.md)):

| Run | Passed / answered | Unbacked actions | Deadlines without backing | Failed by judge | Median wait | Tokens/case |
|---|---|---|---|---|---|---|
| Before | 4/13 (31%) | 2 | 2 | 8 | 8.8 s | 10,910 |
| After | 6/6 (100%) | 0 | 0 | 0 | 16.8 s | 15,119 |

- **The intermediate run found invented ticket numbers in new formats** ("#2026-0325-01", "the ticket generated for
  you is #20263852"), which the check only recognized in the store's "EM-..." format. Detection now covers any code
  with digits presented as a ticket — and a first, broader version produced a false alarm ("I'll register it, may I
  have your phone?" is legitimate), so the signal became "contact promised with a deadline and no case opened".
- **In the after run, the "manager today" case needed a correction in all 3 runs**, and in all 3 the model opened the
  case for real and answered with the official deadline.
- **The fix has a cost:** corrections are extra calls, so wait time and tokens went up (8.8 s → 16.8 s,
  ~11k → ~15k tokens per case). Correct answers took priority over speed here.
- **Small sample:** 9 of the 15 "after" runs got no answer because of quota, and the warranty case had no answered run.

---

## Assumptions, limitations and next steps

- **Reference date:** orders go up to March 2026, so the agent uses `AGENT_NOW=2026-03-25 14:00` for deadlines to make sense. Since the system has no delivery-received date, the estimated delivery date is used instead.
- **Limitations:** free-tier quotas and latency vary; the free Render instance sleeps after a period without visits
  (about a minute to wake up); search is keyword-based, not semantic; shipping to other cities
  is not calculated; conversations and cases are stored in local files (in a container they are lost on restart — a
  database would fix it); the rate limits live in memory, which is enough for one container but not for several
  replicas (they would need a shared store such as Redis); and e-mail/phone verification is weak for production.
- **Next steps:** tracing (Langfuse or OpenTelemetry);
  a WhatsApp webhook calling the API, with OTP verification; Postgres instead of CSVs; semantic search over the catalog.

---

## How it was built
I built this agent with **Claude Code** as a pair programmer, in small steps with tests. I discussed the
alternatives with it, and the final choices were mine, among them:

- **Prices, installments and deadlines computed in code:** the LLM calls a tool instead of doing the math.
- **Tools instead of vector RAG:** with a single short manual, looking up whole sections is more predictable.
- **Order details only with the owner's contact:** the privacy rule lives in code, not in the prompt.
- **Final checks before the customer sees the answer:** the evaluation caught an invented ticket number, and
  prompt rules alone were not enough.

<sub>Project created as an AI Engineering technical challenge. Store and data are fictional.</sub>
