# Windows Development Environment Setup

## 1. Objectives

Build a clean, modern, reproducible development environment for:

- Quantitative finance and algorithmic trading
- Python and data science
- Artificial intelligence and LLM applications
- Web development
- Cloud infrastructure
- Personal software projects

### Design principles

- Native Windows development.
- No WSL or local Ubuntu installation.
- Linux environments run on remote virtual machines.
- Isolated dependencies per project.
- Version-controlled source code.
- Minimal global installations.
- Reproducible development environments.

## 2. Technology stack

| Tool | Purpose |
|---|---|
| Windows | Operating system |
| PowerShell | Primary terminal |
| VS Code | Development environment |
| Git | Version control |
| GitHub CLI | GitHub management |
| uv | Python and dependency management |
| Python | Quantitative finance, data science and AI |
| fnm | Node.js version management |
| Node.js | JavaScript runtime |
| npm | JavaScript dependency management |
| Vite | Web development tooling |
| React | Web interfaces |
| TypeScript | Typed JavaScript |
| Ruff | Python linting and formatting |
| Oxlint | JavaScript and TypeScript linting |
| Jupyter | Interactive research |
| Codex | AI coding agent |
| Claude Code | AI coding agent |
| OpenSSH | Remote server access |

## 3. Initial Windows configuration

Before installing development tools:

- Install Windows updates.
- Update hardware drivers.
- Verify Microsoft Defender is active.
- Verify disk encryption and securely store the recovery key.
- Configure personal document backups.
- Keep development repositories outside OneDrive-synchronized directories.

Use PowerShell instead of CMD as the primary terminal.

## 4. Directory organization

Recommended structure:

- ~/dev — development projects and repositories
- ~/dev/sandbox — experiments and temporary projects
- ~/dev/knowledge-base — technical documentation
- ~/data — shared datasets and market data
- ~/Documents — personal documents
- ~/Pictures — personal photographs
- ~/Downloads — temporary downloads
- ~/Desktop — shortcuts and temporary workspace

The exact project categories can evolve over time.

Do not store active Git repositories in synchronized OneDrive or Google Drive directories.

## 5. Install Git

    winget install --id Git.Git -e --source winget

Verify:

    git --version

Configure identity:

    git config --global user.name "Your Name"
    git config --global user.email "Your GitHub Email"
    git config --global init.defaultBranch main
    git config --global core.editor "code --wait"

Verify configuration:

    git config --global --list

## 6. Install GitHub CLI

    winget install --id GitHub.cli -e --source winget

Restart PowerShell.

    gh --version
    gh auth login

Authentication options:

- Host: GitHub.com
- Protocol: HTTPS
- Authenticate Git: Yes
- Authentication method: Web browser

Verify:

    gh auth status

SSH authentication is not required for GitHub when using HTTPS.

## 7. Install uv

    winget install --id astral-sh.uv -e --source winget

Verify:

    uv --version

Configure executable PATH if necessary:

    uv python update-shell

Restart PowerShell.

## 8. Install Python

Install Python through uv rather than using standalone installers.

    uv python install 3.12
    uv python install 3.13

Verify:

    uv python list --only-installed
    uv run --python 3.12 python --version
    uv run --python 3.13 python --version

Python versions should be selected according to each project's compatibility requirements.

Do not install project libraries globally.

## 9. Install Visual Studio Code

    winget install --id Microsoft.VisualStudioCode -e --source winget

Verify:

    code --version

Install essential extensions:

    code --install-extension ms-python.python
    code --install-extension ms-python.vscode-pylance
    code --install-extension ms-toolsai.jupyter
    code --install-extension charliermarsh.ruff
    code --install-extension openai.chatgpt
    code --install-extension anthropic.claude-code
    code --install-extension ms-vscode-remote.remote-ssh

List installed extensions:

    code --list-extensions

Additional extensions should be installed only when required.

## 10. Configure VS Code

Open the Command Palette:

Ctrl + Shift + P

Select:

Preferences: Open User Settings (JSON)

Merge the following configuration with existing user settings:

    {
        "editor.fontSize": 14,
        "editor.minimap.enabled": false,
        "editor.bracketPairColorization.enabled": true,
        "editor.formatOnSave": true,
        "files.trimTrailingWhitespace": true,
        "files.insertFinalNewline": true,
        "terminal.integrated.defaultProfile.windows": "PowerShell",
        "python.terminal.activateEnvironment": true,
        "python.analysis.typeCheckingMode": "basic",
        "[python]": {
            "editor.defaultFormatter": "charliermarsh.ruff",
            "editor.formatOnSave": true,
            "editor.codeActionsOnSave": {
                "source.organizeImports.ruff": "explicit",
                "source.fixAll.ruff": "explicit"
            }
        },
        "files.exclude": {
            "**/__pycache__": true,
            "**/.pytest_cache": true,
            "**/.ruff_cache": true
        },
        "search.exclude": {
            "**/.venv": true,
            "**/node_modules": true,
            "**/__pycache__": true,
            "**/.ruff_cache": true
        },
        "git.autofetch": false
    }

Do not configure a fixed global Python interpreter.

Each project should use its own virtual environment.

## 11. Validate Python environment

Create a sandbox project:

    cd ~/dev/sandbox
    uv init test-environment --python 3.13
    cd test-environment

Install dependencies:

    uv add numpy pandas polars duckdb matplotlib
    uv add --dev ipykernel pytest ruff

Open the project:

    code .

Select the local Python interpreter:

    .venv\Scripts\python.exe

Validate:

    uv run python -c "import sys; print(sys.executable)"

    uv run python -c "import numpy, pandas, polars, duckdb, matplotlib; print('Environment OK')"

Inspect dependencies:

    uv tree

Create a Jupyter notebook and select the project's virtual environment as its kernel.

## 12. Install fnm

Use fnm to manage Node.js versions.

    winget install --id Schniz.fnm -e --source winget

Restart PowerShell.

    fnm --version

Create the PowerShell profile if required:

    if (!(Test-Path $PROFILE)) {
        New-Item -ItemType File -Path $PROFILE -Force
    }

Open the profile:

    code $PROFILE

Add:

    fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression

If PowerShell prevents the profile from loading, inspect its execution policy:

    Get-ExecutionPolicy -List

On a personal development computer, enable locally created scripts:

    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

Do not override organizational security policies.

Restart PowerShell.

Validate integration:

    $env:FNM_MULTISHELL_PATH

## 13. Install Node.js

Select an appropriate supported Node.js version.

Original setup used Node.js 26:

    fnm install 26
    fnm default 26
    fnm use 26

Verify:

    node --version
    npm --version
    fnm list

npm is included with Node.js.

Avoid installing project dependencies globally.

## 14. Validate web development environment

Create a sandbox application:

    cd ~/dev/sandbox
    npm create vite@latest test-web -- --template react-ts

When prompted:

- Linter: Oxlint
- Vite DevTools: No
- Install dependencies and start: Yes

If dependencies were not installed automatically:

    cd test-web
    npm install
    npm run dev

Open the local URL displayed in the terminal.

Open the project in VS Code:

    code .

Stop the development server when finished:

Ctrl + C

## 15. Configure AI coding agents

### Codex

- Install the official OpenAI VS Code extension.
- Authenticate with the ChatGPT account.
- Review permissions before allowing commands or file modifications.

### Claude Code

- Install the official Anthropic VS Code extension.
- Authenticate using the appropriate Claude subscription.
- Keep application API credentials separate from coding-agent subscriptions.

Never store API keys or access tokens in Git repositories.

## 16. Remote infrastructure

OpenSSH is available on Windows.

Verify:

    ssh -V

Inspect existing keys:

    Get-ChildItem ~/.ssh -Force

Remote access to Azure should be configured separately when required.

Prefer a dedicated SSH key per device, protected by a passphrase.

Never share private SSH keys.

Remote SSH configuration was intentionally postponed during the original setup.

## 17. Troubleshooting

### Winget certificate error

Error:

    0x8a15005e

If the Microsoft Store source fails but the package is available through winget, specify the working source:

    winget install --id PACKAGE.ID -e --source winget

Do not disable certificate validation.

### Command not recognized after installation

Restart PowerShell or VS Code to reload PATH.

### PowerShell profile cannot be loaded

Inspect execution policies and use RemoteSigned at CurrentUser scope when appropriate.

### VS Code Restricted Mode

Trust a workspace only when its files and code come from a trusted source.

### CMD does not recognize the home directory shortcut

Use PowerShell.

PowerShell:

    cd ~/dev

CMD:

    cd %USERPROFILE%\dev

### Python interpreter not detected

Use:

Python: Select Interpreter

Select:

    .venv\Scripts\python.exe

### Port already in use

Check the local URL printed by Vite. It may select a different available port.

## 18. Optional future tools

Install only when justified by project requirements.

| Tool | Use case |
|
