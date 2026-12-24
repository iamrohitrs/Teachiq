# TeachIQ

**An AI-powered teaching rehearsal and understanding assessment platform.**

TeachIQ lets you rehearse an explanation by teaching an AI novice. It evaluates claims against an instructor-approved curriculum, asks adaptive follow-up questions, and produces a spoken teach-back alongside a report identifying the learner's beliefs, misconceptions, and remaining knowledge gaps.

You can speak or type, inspect the evidence behind evaluations, and return to saved sessions.

## Quickstart

**Prerequisites:** Node.js 22 and npm.

Copy `.env.example` to `.env.local`.

For the OpenAI runtime, configure:

```bash
OPENAI_API_KEY=your_key_here
REALTIME_MODEL=gpt-realtime-2.1
REASONING_PROVIDER=openai
REASONING_MODEL=gpt-4.1
REASONING_MODEL_DEEP=gpt-4.1
```

The Anthropic reasoning path is also supported:

```bash
REASONING_PROVIDER=anthropic
ANTHROPIC_API_KEY=your_key_here
```

Choose the corresponding reasoning models for your provider.

Install dependencies and start the development server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Session Persistence

Session snapshots under `data/sessions/` restore automatically when a saved session or report URL is reopened after a restart.

Keep `data/` on macOS/Linux local storage supporting directory `fsync` and run one server process.

Set `TEACHIQ_DATA_DIR` to use another directory for both sessions and approved packs.

Corrupt snapshots fail visibly without being overwritten. Reading a session never starts a paid model job. In-flight work resumes on the next transcript or Finish action. Voice reconnects separately.

See [recovery boundaries](docs/ARCHITECTURE.md#validation-and-limits).

## Architecture

See the [architecture guide](docs/ARCHITECTURE.md) for implementation paths, context boundaries, and storage limitations.

### Live Rehearsal Architecture

```text
                         TEACHIQ LIVE REHEARSAL

 teacher / student ──voice──► OpenAI Realtime novice
         │                         │
         └──── final transcript ───┴──► session store ──► SSE ──► live room
                                             │
                   ┌─────────────────────────┴─────────────────────────┐
                   │            fast evidence loop                    │
                   │  claim mapper → verifier → coverage → pedagogy   │
                   └─────────────────────────┬─────────────────────────┘
                                             │ directive
                                             └──────────► novice asks / hints

 finish ──► learner model ──► isolated teach-back ──► report composer ──► report
                                 (taught beliefs only)             │
                                                                   └─► expert review

 syllabus ──► compiler agents ──► inspectable pack draft ──► instructor approval
```

## Loop Engineering

TeachIQ is an agentic harness, not a learning chatbot with extra personas.

Each agent maintains distinct state, operates on different evidence, and emits structured output that drives the next stage.

### 1. Live Evidence Loop

```text
                  ┌──────────────────────────────────────────────────────┐
you speak ─► Claim mapper ─► Verifier ─► Coverage ─► Pedagogy ─► TeachIQ asks
   ▲                                                                     │
   └──────────────────────────── you answer ◄────────────────────────────┘
```

The live loop extracts an `AtomicClaim`, verifies its actual meaning against the approved curriculum contract, updates coverage, then asks the pedagogy orchestrator to select one question and emit a `Directive` with its reason recorded.

Keyword matches never establish contradictions on their own; negations and refutations are verified in context.

The resulting question and answer begin the next cycle.

### 2. Curriculum Compilation Loop

The compile loop generates a complete runtime pack from the source, including:

- Linked learning objectives.
- Concept graphs.
- Misconception probes.
- Transfer probes.

It validates references and exact objective quotations, passes the draft through a pack critic, and stops for human approval.

Approved packs are saved under `data/packs/` and selected directly in session setup.

Its output is a versioned evaluation contract: human judgment compiled once, then executed consistently in every session.

### 3. Learner Model and Teach-Back

The learner-model loop waits for pending claim verification before teach-back, reconstructs beliefs once per evidence revision, and refreshes them before the report if the user corrected the novice.

Live questions do not wait for belief reconstruction.

Teach-back receives the reconstructed learner beliefs rather than the reference pack.

### Agent Communication

These agents are not theater.

- `AgentEvent` records what each stage observed or changed.
- `AtomicClaim` carries testable evidence through verification.
- `Directive` is the explicit steering instruction consumed by the novice.

These types make the hand-offs inspectable rather than implicit prompt choreography.

### Context Isolation

Three context boundaries create three different minds on the same model tiers:

1. **Novice:** Knowledge-bounded.
2. **Verifier:** Grounded in the approved curriculum pack.
3. **Teach-back generator:** Code-isolated from the answer key.

A runtime guard detects selected verbatim reference strings before teach-back generation, alongside code that limits serialized context.

This is not a guarantee against every form of semantic leakage.

## Technology Stack

- **Application:** Next.js App Router.
- **Frontend:** React.
- **Voice interaction:** OpenAI Realtime API.
- **Reasoning providers:** OpenAI and Anthropic.
- **Agent orchestration:** Structured reasoning helpers and specialized agent stages.
- **Live updates:** Server-Sent Events (SSE).
- **Session persistence:** In-memory session store and JSON snapshots.
- **Curriculum storage:** Versioned approved packs.
- **Validation:** Automated tests, type checking, linting, and production builds.

The Next.js App Router hosts the UI and APIs. An in-memory store plus JSON snapshots holds sessions; SSE streams server-side agent events to the room; OpenAI Realtime handles live voice; and structured reasoning helpers support both OpenAI and Anthropic providers.

Teach-back receives reconstructed learner beliefs in a context isolated from the reference pack.

## Local Validation

Run the complete validation suite:

```bash
npm ci
npm test
npm run typecheck
npm run lint
npm run build
```

`npm test` uses mocked model boundaries, real session/pack persistence in a temporary directory, and React reconciliation checks.

It never loads provider SDKs or makes network calls.

The older `scripts/*Smoke.ts` provider exercises are opt-in live checks and are not part of this suite.

The build downloads the declared Google fonts. Electron packaging remains a separate operation.

## Project Structure

The project is organized into:

- `app/` — Application routes and API endpoints.
- `docs/` — Architecture and technical documentation.
- `data/` — Session snapshots and approved curriculum packs.
- `scripts/` — Development and validation utilities.
- `src/` — Core application logic and agent workflows.

## License

See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for licensing information and third-party acknowledgements.

---

**TeachIQ — Learn by teaching.**
