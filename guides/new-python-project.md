# Starting a New Python Project

## 1. Define the project

Before writing code, answer:

- What problem does the project solve?
- What are the expected inputs and outputs?
- What data sources are required?
- What defines a successful result?
- Is this an experiment, a reusable application or a production service?

Start simple. Add architectural complexity only when justified.

## 2. Choose the project location

- Personal development: ~/dev/
- Bluegrey: dedicated Bluegrey directory
- Experiments: ~/dev/sandbox/
- Shared datasets: ~/data/

Use lowercase project names separated by hyphens.

## 3. Initialize the project

    cd ~/dev/sandbox
    uv init my-project --python 3.13
    cd my-project

For a project intended to become an installable Python package:

    uv init --package my-project --python 3.13

Select the Python version according to dependency compatibility and deployment requirements.

## 4. Install dependencies

### Quantitative research

    uv add numpy pandas polars scipy
    uv add duckdb pyarrow
    uv add matplotlib plotly

### Machine learning

    uv add scikit-learn statsmodels

### LLM applications

    uv add openai anthropic pydantic python-dotenv

### API development

    uv add fastapi uvicorn

### Development tools

    uv add --dev pytest ruff ipykernel

Install only the dependencies required by the project.

## 5. Recommended project structure

    my-project/
    ├── src/
    │   └── my_project/
    │       ├── __init__.py
    │       └── core.py
    ├── tests/
    ├── notebooks/
    ├── scripts/
    ├── config/
    ├── docs/
    ├── outputs/
    ├── .venv/
    ├── .env
    ├── .env.example
    ├── .gitignore
    ├── .python-version
    ├── AGENTS.md
    ├── CLAUDE.md
    ├── pyproject.toml
    ├── uv.lock
    └── README.md

This is a reference structure for mature projects, not a mandatory starting point.

For simple experiments, a single Python script and pyproject.toml may be sufficient.

## 6. Configure Git exclusions

Review or create .gitignore with relevant entries:

    .venv/
    __pycache__/
    *.py[cod]
    .pytest_cache/
    .ruff_cache/
    .ipynb_checkpoints/
    .env
    .env.*
    !.env.example
    outputs/
    logs/
    dist/
    build/
    *.egg-info/

Exclude large datasets separately when required.

Never commit credentials, private keys or broker authentication details.

## 7. Configure Ruff and pytest

Add appropriate configuration to pyproject.toml:

    [tool.ruff]
    line-length = 100

    [tool.ruff.lint]
    select = ["E", "F", "I"]

    [tool.pytest.ini_options]
    testpaths = ["tests"]

Run:

    uv run ruff check .
    uv run ruff format .
    uv run pytest

Create at least one test before running pytest.

## 8. Open the project in VS Code

    code .

Select the local interpreter:

    .venv\Scripts\python.exe

Verify:

    uv run python -c "import sys; print(sys.executable)"

For notebooks, select the same virtual environment as the kernel.

## 9. Create project documentation

The README should explain:

- Project objective
- Installation instructions
- Required configuration
- Data sources
- Execution commands
- Testing instructions
- Known limitations

Keep documentation synchronized with the implementation.

## 10. Configure AI coding agents

Create AGENTS.md and, if using Claude Code, CLAUDE.md.

Include:

- Project objectives
- Architecture
- Technology stack
- Coding conventions
- Dependency management through uv
- Testing procedures
- Data handling requirements
- Security restrictions

Example instructions:

    Use uv for dependency management.

    Do not install packages globally.

    Review existing code before making changes.

    Prefer small, testable functions.

    Add tests for important calculations.

    Never expose credentials or API keys.

    Do not execute live trading orders.

    Do not deploy to remote infrastructure without approval.

Keep shared instructions consistent across both agents.

## 11. Separate configuration from code

Use environment variables for sensitive runtime configuration.

Example .env.example:

    APP_ENV=development
    DATA_DIR=
    OPENAI_API_KEY=
    ANTHROPIC_API_KEY=

The real .env file remains local.

Load environment variables explicitly when required by the application.

Use relative paths or configurable data directories instead of hardcoded personal Windows paths.

This improves compatibility with Linux deployments.

## 12. Data management

Prefer:

- Parquet for large analytical datasets.
- DuckDB for local analytical SQL.
- Polars for efficient data processing.
- NumPy for numerical calculations.

Separate:

- Raw data
- Cleaned data
- Derived features
- Model outputs
- Research results

Keep original data immutable where possible.

Record data sources, extraction dates and transformations.

## 13. Research reproducibility

For quantitative research:

- Record random seeds.
- Record dataset versions.
- Record model parameters.
- Preserve dependency lockfiles.
- Separate training and evaluation datasets.
- Document transaction cost assumptions.
- Avoid look-ahead bias.
- Avoid survivorship bias.
- Validate results independently.
- Record strategy limitations.

A profitable backtest is not sufficient evidence of a robust trading strategy.

## 14. Create a GitHub repository

Review files before staging:

    git status

If the project is not already a Git repository:

    git init

Stage and commit:

    git add .
    git diff --staged
    git commit -m "Initialize project"

Create the remote repository:

    gh repo create my-project --private --source=. --remote=origin --push

Verify:

    git remote -v
    gh repo view --web

For shared Bluegrey projects, create the repository under the appropriate organization instead of the personal account when agreed with the team.

## 15. Daily development workflow

    git status
    git pull --ff-only

Implement changes.

    uv run ruff check .
    uv run pytest
    git diff

Stage relevant files:

    git add FILE
    git commit -m "Describe implemented change"
    git push

Use feature branches and pull requests for collaborative repositories.

## 16. Restore the project on another computer

    gh repo clone OWNER/REPO
    cd REPO
    uv sync --locked
    code .

Select the project interpreter.

Restore local credentials separately.

Run tests before executing the application.

## 17. Deployment considerations

The development computer runs Windows.

Remote execution environments may run Ubuntu on Azure.

To preserve portability:

- Avoid hardcoded Windows paths.
- Use pathlib for filesystem operations.
- Keep dependencies locked.
- Document operating-system requirements.
- Test platform-specific behavior.
- Keep secrets outside Git.
- Separate development, paper trading and production configuration.

## 18. Project initialization checklist

- [ ] Define project objectives
- [ ] Select project directory
- [ ] Initialize uv project
- [ ] Select Python version
- [ ] Install required dependencies
- [ ] Configure virtual environment
- [ ] Configure Git exclusions
- [ ] Add development tools
- [ ] Create README
- [ ] Define AI agent instructions
- [ ] Configure environment variables
- [ ] Add initial tests
- [ ] Validate application execution
- [ ] Create private GitHub repository
- [ ] Commit and push initial version

## References

- https://docs.astral.sh/uv/
- https://docs.astral.sh/ruff/
- https://docs.pytest.org/
- https://docs.python.org/
- https://duckdb.org/docs/
- https://docs.pola.rs/
