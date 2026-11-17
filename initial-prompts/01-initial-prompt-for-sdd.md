# Hello World – Python Containerization Demo (Spec-Driven Development)

## Context
- Workspace: Bob SDD demo repository. Use the **🧭 Spec-Driven Development (`sdd`)** mode.
- Follow the SDD skills in `.bob/skills/`:
  - `sdd-sdlc-discovery-gap-analysis`
  - `sdd-requirements-management`
  - `sdd-requirements-traceability`
  - `sdd-mermaid-diagram-readability` (for any Mermaid diagram)
  - `sdd-twelve-factor-compliance` (final check)
- Do **not** ask clarification questions. Record any open point as an explicit **assumption** in the specs.
- Host machine name: **`User Desktop`**. Use exactly this spelling everywhere.

## Objective
Build a **Hello World Python Containerization Demo** for the local machine **User Desktop**. It is a modern single-page web app that runs natively and in Docker with identical behavior.

## Workflow (execute in this order, specification first)
1. **Specify** → `helloworldapp/specs/`
   - Create: `plan.md`, `implementation.md`, `testing.md`, `quickstart.md`.
   - Assign unique IDs: functional `REQ-001…`, non-functional `NFR-001…`, specifications `SPEC-001…`.
   - Every requirement needs measurable acceptance criteria.
   - Create `helloworldapp/specs/README.md` as the index. It has a table with columns `SPEC-ID | Title | Covers (REQ/NFR) | Link`, and each SPEC-ID links to its section by relative link, e.g. `[SPEC-001](implementation.md#spec-001)`.
   - Create `helloworldapp/specs/traceability.md`, a matrix: `REQ/NFR → SPEC → code file → test`.
   - Optionally add one Mermaid diagram (architecture or flow), readable and with few nodes.
2. **Implement** → `helloworldapp/code/` (follow the specs)
3. **Test** → `helloworldapp/tests/`
4. **Automate** → `helloworldapp/automations/` (scripts to run natively, run with Docker Compose, and run tests)
5. **Verify**: run the tests and the 12-factor review, and fix findings. Then update the traceability matrix with the actual files and results.

## Functional Requirements

### 1. UI
- Single-page app in **Vanilla HTML / CSS / JavaScript**, served by Python.
- Dark theme, glassmorphism style:
  - semi-transparent panels with `backdrop-filter: blur()`
  - `border-radius ≥ 12px`, soft shadows, cohesive accent colors
  - responsive, content centered on desktop and mobile
- Elements:
  - Title header: **"Hello World – Python Containerization Demo"**
  - Text input (`<input type="text">`) for a custom message, e.g. *"User Desktop is awesome"*
  - Prominent **"Generate Greeting"** button with hover and press animation
  - Output area (`<pre>` or `<textarea readonly>`) in a **monospaced font**
  - Footer/status bar showing the environment:
    - native → `User Desktop – Local`
    - Docker → the container hostname

### 2. Message Conversion Logic
- On every click of **Generate Greeting**, call a small, testable function `generateGreeting(msg)`.
- Input `"User Desktop is awesome"` produces exactly:
  `Hello World! ✦ User Desktop is awesome ✦ Powered by Python on User Desktop`
- Empty or whitespace-only input produces exactly: `Hello World!`
- The output must always contain the literal string `Hello World`.

### 3. Containerization
- `Dockerfile`:
  - **multi-stage**, minimal final image
  - only the dependencies needed to serve the app (e.g. Python `http.server` or Flask)
  - exposes port **8080**
  - starts the server on `0.0.0.0`
- `docker-compose.yml`:
  - maps `8080:8080`
  - `restart: unless-stopped`
  - `container_name: user-desktop-helloworld`
- `.dockerignore`: excludes `.git/`, `node_modules/`, `__pycache__/`, `*.md`, tests, and similar files.
- The app must run natively (`python app.py`) and in Docker with identical behavior.

## Non-Functional / Technical Constraints
- Python **3.11+**.
- 100 % local: no external API calls, no CDN or web-font downloads.
- Configuration (port, host) via environment variables with defaults (12-factor).
- Clean, professional tone in all in-app text.

## Deliverable Structure
```text
helloworldapp/
├── README.md
├── specs/            # README.md (SPEC index), plan.md, implementation.md, testing.md, quickstart.md, traceability.md
├── code/             # app.py, static/ (HTML, CSS, JS), Dockerfile, docker-compose.yml, .dockerignore
├── tests/            # unit tests for generateGreeting + server/footer behavior
└── automations/      # run-native, run-docker, run-tests scripts
```

`helloworldapp/README.md` must cover:
- project purpose and how it demonstrates containerization
- prerequisites (Docker Desktop or Docker Engine, Python 3.11+)
- step-by-step run instructions for native and containerized modes
- a mention of `User Desktop` as the host name

## Acceptance Criteria
- [ ] `helloworldapp/specs/README.md` lists every SPEC-ID with a working relative link.
- [ ] Every REQ/NFR is traced to a SPEC, a code file, and a test in `traceability.md`.
- [ ] `docker compose up` starts the app without errors, and the UI is reachable at `http://localhost:8080`.
- [ ] Any custom message produces output containing `Hello World`; empty input produces `Hello World!`.
- [ ] The UI shows the dark glassmorphism style with rounded elements, and the footer shows the correct environment text.
- [ ] The container name is `user-desktop-helloworld`, and `User Desktop` appears in the footer and README.
- [ ] All tests pass, and the 12-factor review has no unresolved findings.
- [ ] All deliverable files exist and are consistent with each other.