# uv — Python Cheat Sheet

Official documentation: https://docs.astral.sh/uv/

## 1. Python versions

| Command | Description |
|---|---|
| `uv python list` | List available Python versions |
| `uv python list --only-installed` | List installed versions |
| `uv python install 3.13` | Install Python 3.13 |
| `uv python pin 3.13` | Pin project Python version |
| `uv python find 3.13` | Locate Python interpreter |
| `uv python uninstall 3.13` | Uninstall Python 3.13 |

## 2. Project management

| Command | Description |
|---|---|
| `uv init my-project --python 3.13` | Create a project |
| `uv sync` | Synchronize project dependencies |
| `uv sync --locked` | Synchronize without modifying lockfile |
| `uv sync --no-dev` | Exclude development dependencies |
| `uv tree` | Display dependency tree |
| `uv lock` | Resolve and lock dependencies |

## 3. Dependencies

| Command | Description |
|---|---|
| `uv add pandas` | Add a dependency |
| `uv add numpy scipy` | Add multiple dependencies |
| `uv add --dev pytest ruff` | Add development dependencies |
| `uv add "pandas>=2.0"` | Add dependency with version constraint |
| `uv remove pandas` | Remove dependency |
| `uv add -r requirements.txt` | Import requirements |
| `uv lock --upgrade` | Update all locked dependencies |
| `uv lock --upgrade-package pandas` | Update one locked dependency |

## 4. Execution

| Command | Description |
|---|---|
| `uv run python main.py` | Run Python script |
| `uv run python --version` | Check project Python version |
| `uv run pytest` | Run tests |
| `uv run ruff check .` | Lint code |
| `uv run ruff check --fix .` | Fix linting issues |
| `uv run ruff format .` | Format code |
| `uvx ruff check .` | Run tool in isolated environment |

## 5. Maintenance

| Command | Description |
|---|---|
| `uv --version` | Check uv version |
| `uv cache dir` | Locate cache |
| `uv cache size` | Inspect cache size |
| `uv cache prune` | Remove unused cache entries |
| `uv cache clean` | Clear cache |
| `uv --help` | Display help |

## 6. Important project files

| File | Purpose | Commit to Git |
|---|---|---|
| pyproject.toml | Project configuration | Yes |
| uv.lock | Locked dependencies | Yes |
| .python-version | Python version | Yes |
| .gitignore | Git exclusions | Yes |
| .venv/ | Virtual environment | No |
| .env | Secrets and credentials | No |
| README.md | Project documentation | Yes |

## 7. Recommended data science stack

| Package | Purpose |
|---|---|
| numpy | Numerical computing |
| pandas | Data analysis |
| polars | High-performance data processing |
| scipy | Scientific computing |
| duckdb | Analytical SQL |
| pyarrow | Arrow and Parquet |
| matplotlib | Visualization |
| plotly | Interactive charts |
| statsmodels | Statistical modelling |
| scikit-learn | Machine learning |
| ipykernel | Jupyter notebooks |
| pytest | Testing |
| ruff | Linting and formatting |

Install only the dependencies required by each project.

## 8. Standard workflow

### New project

1. Navigate to the appropriate development folder.
2. Run `uv init my-project --python 3.13`.
3. Enter the project directory.
4. Add required dependencies with `uv add`.
5. Open VS Code with `code .`.
6. Select the project's .venv interpreter.
7. Develop, test and commit.

### Existing repository

1. Clone the repository using GitHub CLI.
2. Inspect pyproject.toml and uv.lock.
3. Run `uv sync --locked` if the project uses uv.
4. Open VS Code.
5. Select the project interpreter.

Do not run uv init on an existing project without reviewing its configuration.

## 9. Best practices

- One virtual environment per project.
- Avoid global package installations.
- Use uv add instead of pip install in uv-managed projects.
- Commit uv.lock and pyproject.toml.
- Never commit .venv or secrets.
- Use uv run to execute project commands.
- Review dependency upgrades before deploying to production.
