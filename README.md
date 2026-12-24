# TeachIQ

**Learn by teaching. An AI-powered teaching rehearsal and understanding assessment platform.**

TeachIQ lets you rehearse an explanation by teaching an AI novice. It evaluates your claims against an instructor-approved curriculum, asks adaptive follow-up questions, and produces a spoken teach-back alongside a report identifying the learner's beliefs, misconceptions, and remaining knowledge gaps.

You can speak or type, inspect the evidence behind evaluations, and return to saved sessions.

---

## Features

- **Interactive teaching rehearsal:** Explain a topic to an AI novice through voice or text.
- **Evidence-based evaluation:** Claims are checked against an instructor-approved curriculum.
- **Adaptive questioning:** Follow-up questions respond to your explanations and demonstrated understanding.
- **Learner modelling:** Reconstructs what the learner believes, including misconceptions and corrections.
- **Teach-back:** The AI explains the topic using the learner's reconstructed understanding.
- **Learning reports:** Review demonstrated knowledge, misconceptions, and remaining gaps.
- **Session persistence:** Return to saved sessions and reports after restarting the server.
- **Curriculum compilation:** Generate inspectable curriculum packs that can be reviewed and approved by an instructor.

## Getting Started

Follow these instructions to run TeachIQ locally on macOS, Windows, or Linux.

### 1. Prerequisites

You will need:

- Node.js 22.x
- npm (included with Node.js)
- Git
- An OpenAI API key for the default voice and reasoning configuration

Download Node.js 22 from the [official Node.js website](https://nodejs.org/en/download/).

After installation, open Terminal and verify:

```bash
node -v
npm -v
git --version
```

Make sure Node reports version 22.x.

### 2. Download the project

Open Terminal and run:

```bash
git clone https://github.com/iamrohitrs/Teachiq.git
cd Teachiq
```

Alternatively, download the repository using GitHub's **Code → Download ZIP** option and extract it.

### 3. Configure environment variables

Create your local environment file:

```bash
cp .env.example .env.local
```

Open `.env.local` in a text editor and add your API key:

```env
OPENAI_API_KEY=your_openai_api_key

REALTIME_MODEL=gpt-realtime-2.1

REASONING_PROVIDER=openai
REASONING_MODEL=gpt-4.1
REASONING_MODEL_DEEP=gpt-4.1

ANTHROPIC_API_KEY=
```

Replace `your_openai_api_key` with your own OpenAI API key.

You can obtain an API key from the [OpenAI Platform](https://platform.openai.com/api-keys).

**Important:**
- API access and applicable billing are required.
- Keep API keys private. Never commit `.env.local` or share it publicly.
- `.env.example` is a template; `.env.local` contains your private configuration.
- The default configuration uses OpenAI for voice and reasoning.

### 4. Install dependencies

From inside the project directory, run:

```bash
npm ci
```

This installs the dependencies specified by the project's lockfile.

### 5. Start TeachIQ

Run:

```bash
npm run dev
```

Once the development server starts, open:

**http://localhost:3000**

TeachIQ should now be available in your browser.

To stop the server, press `Control + C` in Terminal.

---

## Alternative Reasoning Provider

TeachIQ also supports Anthropic for its reasoning provider.

To use Anthropic, configure the following in `.env.local`:

```env
REASONING_PROVIDER=anthropic
ANTHROPIC_API_KEY=your_anthropic_api_key
REASONING_MODEL=your_anthropic_model
REASONING_MODEL_DEEP=your_anthropic_model
```

Use model identifiers supported by your Anthropic account.

The OpenAI Realtime voice configuration remains separate.

---

## Architecture

TeachIQ is an agentic learning harness, not simply a chatbot with multiple personas.

Each agent maintains distinct state, operates on different evidence, and emits structured output that drives the next stage.

### Live Rehearsal Architecture

```text
                         TEACHIQ LIVE REHEARSAL

 teacher / student ──voice──► OpenAI Realtime novice
         │                         │
         └──── final transcript ───┴──► session store ──► SSE ──► live room
                                             │
                   ┌─────────────────────────┴─────────────────────────┐
                   │              fast evidence loop                   │
                   │  claim mapper → verifier → coverage → pedagogy   │
                   └─────────────────────────┬─────────────────────────┘
                                             │ directive
                                             └──────────► novice asks / hints

 finish ──► learner model ──► isolated teach-back ──► report composer ──► report
                                 (taught beliefs only)

 syllabus ──► compiler agents ──► inspectable pack draft ──► instructor approval
```

### 1. Live Evidence Loop

The live loop extracts an `AtomicClaim`, verifies its actual meaning against the approved curriculum contract, updates coverage, and asks the pedagogy orchestrator to select a question and emit a `Directive`.

Keyword matches alone do not establish contradictions. Negations and refutations are verified in context.

The resulting question and answer begin the next cycle.

### 2. Curriculum Compilation Loop

The curriculum compiler generates runtime packs containing:

- Linked learning objectives.
- Concept graphs.
- Misconception probes.
- Transfer probes.

It validates references and exact objective quotations, passes the draft through a pack critic, and stops for human approval.

Approved packs are stored under `data/packs/` and selected during session setup.

The output is a versioned evaluation contract: human judgment compiled once and executed consistently across sessions.

### 3. Learner Model and Teach-Back

The learner-model loop waits for pending claim verification before teach-back, reconstructs beliefs once per evidence revision, and refreshes them before report generation if the novice was corrected.

Live questions do not wait for belief reconstruction.

Teach-back receives reconstructed learner beliefs rather than the reference curriculum pack.

### 4. Agent Communication

The system uses structured hand-offs:

- `AgentEvent` records what each stage observed or changed.
- `AtomicClaim` carries testable evidence through verification.
- `Directive` provides an explicit steering instruction to the novice.

These structures make agent interactions inspectable rather than relying entirely on implicit prompt choreography.

### 5. Context Isolation

Three context boundaries create distinct responsibilities:

1. **Novice:** Knowledge-bounded.
2. **Verifier:** Grounded in the approved curriculum pack.
3. **Teach-back generator:** Code-isolated from the answer key.

A runtime guard detects selected verbatim reference strings before teach-back generation. This reduces direct answer leakage but does not guarantee protection against every form of semantic leakage.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Application framework | Next.js App Router |
| Frontend | React |
| Voice interaction | OpenAI Realtime API |
| Reasoning providers | OpenAI and Anthropic |
| Agent orchestration | Structured reasoning helpers and specialized agent stages |
| Live updates | Server-Sent Events (SSE) |
| Session persistence | In-memory session store and JSON snapshots |
| Curriculum storage | Versioned approved packs |
| Desktop integration | Electron |
| Validation | Node.js test runner, TypeScript, ESLint |

The Next.js App Router hosts the UI and API endpoints. An in-memory store and JSON snapshots hold sessions, while SSE streams server-side agent events to the live room.

OpenAI Realtime handles live voice interaction, and structured reasoning helpers support OpenAI and Anthropic providers.

---

## Session Persistence

Session snapshots are stored under:

```text
data/sessions/
```

Approved curriculum packs are stored under:

```text
data/packs/
```

The application creates and uses its local data directory for persistence.

Important storage behaviour:

- Saved sessions and report URLs can be reopened after a server restart.
- `TEACHIQ_DATA_DIR` can be set to relocate both sessions and approved packs.
- Use local macOS/Linux storage that supports directory `fsync`.
- Run a single server process when using the local JSON snapshot store.
- Corrupt snapshots fail visibly instead of being silently overwritten.
- Reading a session does not start a paid model job.
- In-flight work resumes on the next transcript or Finish action.
- Voice reconnects separately.

---

## Validation

Run the automated checks from the project root:

```bash
npm test
npm run typecheck
npm run lint
npm run build
```

These checks cover:

- Automated regression tests.
- TypeScript validation.
- ESLint checks.
- Production compilation.

The test suite uses mocked model boundaries, real session and pack persistence in temporary directories, and React reconciliation checks. It does not make live provider API calls.

The production build downloads the declared Google fonts, so an internet connection is required.

Electron packaging is a separate operation and is not required to run the web application.

---

## Project Structure

```text
TeachIQ/
├── app/              # Next.js application routes and API endpoints
├── components/       # UI components and interactive client interfaces
├── docs/             # Architecture, design and demo documentation
├── electron/         # Electron desktop integration
├── lib/              # Core logic, agents, verification and session handling
├── packs/            # Curriculum pack resources
├── scripts/          # Development and validation utilities
├── tests/            # Automated tests
├── .env.example      # Environment variable template
├── package.json      # Dependencies and npm scripts
├── package-lock.json # Locked dependency versions
├── next.config.ts    # Next.js configuration
└── README.md
```

---

## Troubleshooting

**`npm: command not found`**

Node.js and npm are not installed correctly. Install Node.js 22 and reopen Terminal.

**`Missing API key` or authentication errors**

Check that `.env.local` exists in the project root and that your API key is valid.

**Port 3000 is already in use**

Stop the other development server or use the port specified by Next.js in its terminal output.

**The application does not start after changing environment variables**

Stop the server with `Control + C`, save `.env.local`, and run:

```bash
npm run dev
```

**The build fails while downloading fonts**

Check your internet connection and retry the build.

For further implementation details, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/DESIGN.md](docs/DESIGN.md).

---

## License and Acknowledgements

See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for licensing information and third-party acknowledgements.

---

**TeachIQ — Learn by teaching.**
