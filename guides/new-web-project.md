# Starting a New Web Application

## 1. Define the application

Before implementation, define:

- What problem does the application solve?
- Who will use it?
- What information should it display?
- What interactions are required?
- Does it require a backend?
- Does it require persistent data?
- Does it require authentication?
- Will it run locally or be deployed remotely?

Start with the simplest architecture that meets the requirements.

## 2. Default technology stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| fnm | Node.js version management |
| npm | Dependency management |
| React | User interface |
| TypeScript | Type safety |
| Vite | Development and build tooling |
| Oxlint | Code analysis |
| Python | Business logic and financial calculations |
| uv | Python dependency management |
| FastAPI | Backend API |
| DuckDB | Analytical database |
| Parquet | Analytical data storage |

Not every application requires all these technologies.

## 3. Choose the architecture

### Frontend-only application

Suitable for:

- CSV visualization
- Interactive calculators
- Static dashboards
- Simple simulations
- Local prototypes

Architecture:

    Browser
        └── React + TypeScript

### Full-stack application

Suitable for:

- Trading dashboards
- Backtesting interfaces
- LLM applications
- Database-driven applications
- Authenticated applications
- Broker integrations

Architecture:

    Browser
        └── React + TypeScript
                └── HTTP API
                        └── Python + FastAPI
                                ├── Business logic
                                ├── DuckDB / Parquet
                                ├── External APIs
                                └── Trading infrastructure

Keep sensitive logic, credentials and financial execution on the backend.

## 4. Create a frontend-only project

    cd ~/dev/sandbox

    npm create vite@latest my-dashboard -- --template react-ts

When prompted:

- Linter: Oxlint
- Vite DevTools: No
- Install dependencies: Yes

If installation is not automatic:

    cd my-dashboard
    npm install

Open the project:

    code .

Start the development server:

    npm run dev

Open the localhost URL displayed in the terminal.

## 5. Pin the Node.js version

Inspect the active version:

    node --version

Record it in a .node-version file:

    node --version | Set-Content -Encoding ascii .node-version

Commit this file to Git.

The configured fnm PowerShell integration can automatically select the appropriate version when entering the project directory.

## 6. Select dependencies

### Financial dashboards

    npm install recharts

### CSV processing

    npm install papaparse
    npm install -D @types/papaparse

### API requests and caching

    npm install @tanstack/react-query

### Interactive tables

    npm install @tanstack/react-table

### Runtime data validation

    npm install zod

### Application state

    npm install zustand

### Automated testing

    npm install -D vitest

Install dependencies only when required.

Avoid adding multiple libraries that solve the same problem.

## 7. Recommended frontend structure

    my-dashboard/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── features/
    │   ├── hooks/
    │   ├── services/
    │   ├── utils/
    │   ├── types/
    │   ├── styles/
    │   ├── App.tsx
    │   └── main.tsx
    ├── public/
    ├── tests/
    ├── docs/
    ├── node_modules/
    ├── .env.example
    ├── .gitignore
    ├── .node-version
    ├── AGENTS.md
    ├── CLAUDE.md
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    ├── vite.config.ts
    └── README.md

Create additional directories as the application grows.

### Responsibilities

| Directory | Responsibility |
|---|---|
| components | Reusable interface components |
| pages | Application screens |
| features | Domain-specific functionality |
| hooks | Reusable React logic |
| services | API communication |
| utils | General-purpose functions |
| types | TypeScript definitions |
| styles | Visual presentation |
| tests | Automated tests |

## 8. Full-stack project structure

For projects requiring both Python and React, consider a single repository with separate environments:

    trading-dashboard/
    ├── frontend/
    │   ├── src/
    │   ├── package.json
    │   └── package-lock.json
    ├── backend/
    │   ├── src/
    │   ├── tests/
    │   ├── pyproject.toml
    │   └── uv.lock
    ├── docs/
    ├── scripts/
    ├── .gitignore
    ├── AGENTS.md
    ├── CLAUDE.md
    └── README.md

The frontend and backend manage their dependencies independently.

A single repository is convenient for small teams and personal applications.

Independent repositories may be preferable when services have separate ownership or deployment lifecycles.

## 9. Initialize a full-stack application

    cd ~/dev
    mkdir trading-dashboard
    cd trading-dashboard
    git init

Create the frontend:

    npm create vite@latest frontend -- --template react-ts

Create the backend:

    uv init backend --python 3.13 --no-vcs

Install frontend dependencies:

    cd frontend
    npm install
    cd ..

Install backend dependencies:

    cd backend
    uv add fastapi uvicorn
    uv add --dev pytest ruff httpx
    cd ..

Open the entire project:

    code .

## 10. Create a basic backend API

Inside backend, create app.py:

    from fastapi import FastAPI

    app = FastAPI()

    @app.get("/api/health")
    def health():
        return {"status": "ok"}

    @app.get("/api/portfolio")
    def portfolio():
        return {
            "capital": 100000,
            "daily_return": 0.012,
            "currency": "EUR",
        }

Start the backend from its directory:

    uv run uvicorn app:app --reload

Default local address:

    http://127.0.0.1:8000

Interactive API documentation:

    http://127.0.0.1:8000/docs

The portfolio values are illustrative test data.

## 11. Connect frontend and backend

During development, configure Vite to proxy API requests to FastAPI.

In vite.config.ts, add a server configuration to the existing defineConfig object:

    server: {
      proxy: {
        '/api': 'http://127.0.0.1:8000'
      }
    }

Preserve existing React plugins and configuration.

The frontend can then request:

    const response = await fetch('/api/portfolio')

    if (!response.ok) {
      throw new Error('API request failed')
    }

    const portfolio = await response.json()

In production, configure an appropriate reverse proxy or API URL.

The development proxy does not provide production authentication or security.

## 12. Run both environments

Terminal 1 — backend:

    cd backend
    uv run uvicorn app:app --reload

Terminal 2 — frontend:

    cd frontend
    npm run dev

Both services can run simultaneously in separate VS Code terminals.

Use Ctrl + C to stop each service when finished.

## 13. Configuration and secrets

Frontend environment example:

    VITE_API_URL=/api

Backend environment example:

    APP_ENV=development
    DATA_DIR=
    OPENAI_API_KEY=
    ANTHROPIC_API_KEY=

Important:

- VITE_ variables are exposed to the browser.
- Never put API keys or broker credentials in frontend variables.
- Never commit real .env files.
- Commit .env.example files without secrets.
- Load backend configuration explicitly.
- Keep production credentials separate from development credentials.

## 14. Git exclusions

Review the root .gitignore:

    node_modules/
    dist/
    .venv/
    __pycache__/
    .pytest_cache/
    .ruff_cache/
    .env
    .env.*
    !.env.example
    logs/
    outputs/
    *.log

Exclude private datasets and generated financial results where appropriate.

Commit package-lock.json and uv.lock.

## 15. Frontend development principles

- Use TypeScript rather than untyped JavaScript.
- Separate UI components from business logic.
- Keep components small and reusable.
- Handle loading, error and empty states.
- Validate API responses.
- Avoid duplicated state.
- Support responsive layouts.
- Use accessible controls and clear labels.
- Avoid unnecessary dependencies.
- Keep financial values consistent across components.

## 16. Financial dashboard principles

A trading dashboard may display:

- Portfolio equity
- Daily and cumulative returns
- Positions
- Realized and unrealized P&L
- Drawdown
- Volatility
- Sharpe ratio
- Exposure
- Transaction costs
- Strategy performance
- Execution status

Clearly distinguish:

- Historical data
- Simulated data
- Paper trading data
- Live trading data

Display timestamps, currency, data freshness and calculation methodology.

Do not silently replace missing data with zero.

Calculate important financial metrics on the backend and validate them with independent tests.

## 17. AI and LLM application principles

For applications using language models:

- Keep model API calls on the backend.
- Record token usage and costs.
- Define request timeouts.
- Handle provider errors and rate limits.
- Validate structured model outputs.
- Separate prompts from business logic.
- Avoid exposing sensitive data unnecessarily.
- Treat external content and model responses as untrusted input.
- Require explicit approval for sensitive actions.

Never allow an LLM response to directly trigger live financial execution without independent controls.

## 18. Build and validate

Frontend:

    npm run

Review available scripts, then execute:

    npm run lint
    npm run build
    npm run preview

Run the lint command only if defined in package.json.

Backend:

    uv run ruff check .
    uv run pytest

Before deployment, verify:

- No compilation errors.
- No unresolved test failures.
- API requests work.
- Loading and error states work.
- Secrets are not included in frontend bundles.
- Financial calculations are correct.
- Authentication and authorization work where required.

## 19. Configure coding agents

Create AGENTS.md and CLAUDE.md.

Example instructions:

    Frontend: React, TypeScript and Vite.

    Backend: Python, FastAPI and uv.

    Use npm for frontend dependencies.

    Use uv for backend dependencies.

    Keep financial calculations on the backend.

    Never expose credentials in frontend code.

    Review existing architecture before making changes.

    Add tests for important business logic.

    Do not execute live trading orders.

    Do not deploy without explicit approval.

    Keep changes focused and reviewable.

## 20. Publish to GitHub

From the repository root:

    git status
    git add .
    git diff --staged
    git commit -m "Initialize web application"

Create a private repository if a remote does not already exist:

    gh repo create my-dashboard --private --source=. --remote=origin --push

For existing repositories:

    git push

Verify:

    gh repo view --web

## 21. Restore on another computer

    gh repo clone OWNER/REPO

For the frontend:

    cd frontend
    fnm use
    npm ci

For the backend:

    cd ../backend
    uv sync --locked

Restore credentials separately.

Run both development services and validate functionality.

## 22. Deployment considerations

The frontend can be deployed as static assets when appropriate.

The backend requires an execution environment.

Possible infrastructure:

- Local Windows development machine
- Azure Linux VM
- Managed application hosting
- Static frontend hosting
- Container-based infrastructure

Choose deployment according to security, reliability, cost and operational requirements.

Do not expose development servers directly to the public internet.

Trading execution systems should have separate operational controls, monitoring and authorization.

## 23. Project checklist

- [ ] Define application objectives
- [ ] Select frontend-only or full-stack architecture
- [ ] Initialize project
- [ ] Pin runtime versions
- [ ] Install required dependencies
- [ ] Define directory structure
- [ ] Configure Git exclusions
- [ ] Implement initial interface
- [ ] Implement backend if required
- [ ] Configure API communication
- [ ] Protect credentials
- [ ] Add automated tests
- [ ] Configure AI agent instructions
- [ ] Validate production build
- [ ] Create GitHub repository
- [ ] Commit and push

## References

- https://vite.dev/
- https://react.dev/
- https://www.typescriptlang.org/docs/
- https://docs.npmjs.com/
- https://fastapi.tiangolo.com/
- https://docs.astral.sh/uv/
- https://recharts.org/
- https://tanstack.com/
