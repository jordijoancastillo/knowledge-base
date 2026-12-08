# Node.js, npm & fnm — Cheat Sheet

## 1. Understanding the ecosystem

| Tool | Purpose |
|---|---|
| JavaScript | Programming language |
| TypeScript | JavaScript with static typing |
| Node.js | JavaScript runtime outside the browser |
| npm | Package and dependency manager |
| fnm | Node.js version manager |
| Vite | Development server and build tool |
| React | User interface library |
| Oxlint | JavaScript and TypeScript linter |

## 2. Node.js version management — fnm

| Command | Description |
|---|---|
| `fnm --version` | Check fnm version |
| `fnm list` | List installed Node.js versions |
| `fnm list-remote` | List available versions |
| `fnm install 26` | Install Node.js 26 |
| `fnm install --lts` | Install an LTS version |
| `fnm use 26` | Select Node.js 26 |
| `fnm default 26` | Set default version |
| `fnm current` | Display active version |
| `fnm uninstall 26` | Remove Node.js version |
| `node --version` | Check Node.js version |
| `npm --version` | Check npm version |

Use a .node-version file to specify the Node.js version required by a project.

## 3. Project creation

| Command | Description |
|---|---|
| `npm init -y` | Initialize a basic Node.js project |
| `npm create vite@latest` | Create an interactive Vite project |
| `npm create vite@latest my-app -- --template react-ts` | Create a React and TypeScript application |
| `npm install` | Install project dependencies |
| `npm ci` | Clean installation from package-lock.json |
| `npm run` | List available project scripts |

## 4. Dependency management

| Command | Description |
|---|---|
| `npm install recharts` | Add a dependency |
| `npm install axios zod` | Add multiple dependencies |
| `npm install -D prettier` | Add development dependency |
| `npm uninstall recharts` | Remove dependency |
| `npm list --depth=0` | List direct dependencies |
| `npm list` | Inspect dependency tree |
| `npm outdated` | Identify outdated dependencies |
| `npm update` | Update dependencies within allowed ranges |
| `npm view react version` | Check published package version |
| `npm audit` | Check known security vulnerabilities |

Review vulnerabilities before applying fixes.

Avoid running npm audit fix --force without understanding its impact.

## 5. Running applications

| Command | Description |
|---|---|
| `npm run dev` | Start development server, if defined |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build |
| `npm run lint` | Run project linter, if defined |
| `npm test` | Run configured tests |
| `npx oxlint` | Execute Oxlint |
| `node script.js` | Execute JavaScript file |
| Ctrl + C | Stop running server |

The available npm scripts are defined in package.json.

## 6. Important project files

| File | Purpose | Commit to Git |
|---|---|---|
| package.json | Project configuration and dependencies | Yes |
| package-lock.json | Exact resolved dependency versions | Yes |
| .node-version | Required Node.js version | Yes |
| node_modules/ | Installed dependencies | No |
| src/ | Application source code | Yes |
| public/ | Static assets | Yes |
| dist/ | Generated production build | Usually no |
| vite.config.ts | Vite configuration | Yes |
| tsconfig.json | TypeScript configuration | Yes |
| .gitignore | Git exclusions | Yes |
| .env | Local configuration and secrets | No |
| .env.example | Configuration template without secrets | Yes |

## 7. Python vs JavaScript ecosystem

| Python | JavaScript |
|---|---|
| Python interpreter | Node.js |
| uv python install | fnm install |
| uv python pin | .node-version |
| uv init | npm init |
| uv add pandas | npm install package |
| uv add --dev pytest | npm install -D package |
| uv remove pandas | npm uninstall package |
| uv sync --locked | npm ci |
| uv tree | npm list |
| uv run | npm run / npx |
| pyproject.toml | package.json |
| uv.lock | package-lock.json |
| .venv/ | node_modules/ |
| Ruff | Oxlint / Prettier |
| Pytest | Vitest |

These are conceptual equivalents, not exact one-to-one replacements.

## 8. Recommended frontend stack

| Library | Purpose |
|---|---|
| React | User interfaces |
| TypeScript | Type safety |
| Vite | Development and build tooling |
| Recharts | Financial dashboards and charts |
| Plotly.js | Interactive scientific visualization |
| TanStack Query | API data fetching and caching |
| TanStack Table | Interactive data tables |
| Zustand | Application state management |
| Zod | Runtime data validation |
| Tailwind CSS | Interface styling |
| PapaParse | CSV processing |
| Vitest | Automated tests |
| Playwright | Browser automation and testing |

Install only the libraries required by each project.

## 9. Standard workflow — new project

    cd ~/dev/sandbox

    npm create vite@latest my-dashboard -- --template react-ts

    cd my-dashboard

    npm install

    code .

    npm run dev

Open the localhost URL displayed in the terminal.

Changes to source files are normally reflected automatically in the browser through Hot Module Replacement (HMR).

Stop the server with Ctrl + C.

## 10. Standard workflow — existing repository

    gh repo clone OWNER/REPO

    cd REPO

    fnm use

    npm ci

    code .

    npm run dev

Inspect package.json and the project's required Node.js version before installing dependencies. Use fnm use when the project defines a supported version configuration.

## 11. Full-stack architecture

Typical architecture for trading and AI applications:

- Frontend: React + TypeScript + Vite
- Backend: Python + FastAPI
- Data processing: Polars + NumPy
- Analytical database: DuckDB
- Data storage: Parquet
- Communication: REST API or WebSocket
- Remote execution: Azure VM

The frontend displays information and handles user interactions.

The backend implements financial calculations, strategies, data processing and business logic.

Keep broker credentials and LLM API keys on the backend, never in browser-accessible code.

Variables prefixed with VITE_ are exposed to client-side code and must not contain secrets.

## 12. Troubleshooting

### Node.js or npm not recognized

Restart PowerShell and verify fnm initialization.

    fnm list
    fnm current
    $env:FNM_MULTISHELL_PATH

### PowerShell profile blocked

    Get-ExecutionPolicy -List

On a personal development machine, if appropriate:

    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

### Dependencies missing after cloning

    npm ci

### Development port already in use

Check the localhost URL displayed by Vite.

Alternatively:

    npm run dev -- --port 5174

### Inspect project scripts

    npm run

### Cache maintenance

    npm cache verify

## 13. Best practices

- Manage Node.js versions using fnm.
- Prefer supported LTS versions.
- Install dependencies locally per project.
- Commit package-lock.json.
- Use npm ci for reproducible installations.
- Never commit node_modules.
- Never expose API keys in frontend code.
- Review dependencies before installing them.
- Stop unused development servers.
- Avoid unnecessary global installations.
- Use TypeScript for new web applications.
- Keep financial calculations and sensitive logic on the backend.

## Documentation

- https://nodejs.org/docs/latest/api/
- https://docs.npmjs.com/
- https://github.com/Schniz/fnm
- https://vite.dev/
- https://react.dev/
- https://www.typescriptlang.org/docs/
- https://oxc.rs/
