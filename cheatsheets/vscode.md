# Visual Studio Code — Cheat Sheet

## 1. Essential keyboard shortcuts

| Shortcut | Description |
|---|---|
| Ctrl + Shift + P | Command Palette |
| Ctrl + P | Find and open file |
| Ctrl + Shift + F | Search across project |
| Ctrl + F | Search current file |
| Ctrl + H | Find and replace |
| Ctrl + Shift + E | File Explorer |
| Ctrl + Shift + G | Source Control |
| Ctrl + Shift + X | Extensions |
| Ctrl + Shift + D | Run and Debug |
| Ctrl + J | Toggle bottom panel |
| Ctrl + backtick | Toggle integrated terminal |
| Ctrl + B | Toggle primary sidebar |
| Ctrl + S | Save file |
| Ctrl + Shift + N | Open new window |
| Ctrl + W | Close editor |
| Ctrl + Tab | Switch between open editors |
| Ctrl + Shift + V | Preview Markdown |
| Ctrl + K, V | Open Markdown preview to the side |
| Ctrl + K, Z | Zen Mode |

## 2. Code editing

| Shortcut | Description |
|---|---|
| Ctrl + Space | Trigger autocomplete |
| F12 | Go to definition |
| Alt + F12 | Peek definition |
| Shift + F12 | Find references |
| F2 | Rename symbol |
| Ctrl + . | Quick fixes |
| Shift + Alt + F | Format document |
| Alt + Up / Down | Move line |
| Shift + Alt + Up / Down | Duplicate line |
| Ctrl + Shift + K | Delete line |
| Ctrl + D | Select next matching occurrence |
| Alt + Click | Add cursor |
| Ctrl + / | Toggle line comment |
| Ctrl + G | Go to line |
| Ctrl + Shift + O | Find symbol in current file |
| Ctrl + T | Find symbol across workspace |
| Ctrl + Home | Go to beginning of file |
| Ctrl + End | Go to end of file |

## 3. Command-line interface

| Command | Description |
|---|---|
| `code .` | Open current directory |
| `code file.py` | Open specific file |
| `code -n .` | Open project in new window |
| `code -r .` | Reuse existing window |
| `code --diff file1.py file2.py` | Compare files |
| `code --version` | Check VS Code version |
| `code --list-extensions` | List installed extensions |
| `code --list-extensions --show-versions` | List extensions and versions |
| `code --install-extension EXTENSION_ID` | Install extension |
| `code --uninstall-extension EXTENSION_ID` | Remove extension |
| `code --disable-extensions` | Start without extensions |
| `code --status` | Display diagnostic information |

## 4. Recommended extensions

| Extension ID | Purpose |
|---|---|
| ms-python.python | Python integration |
| ms-python.vscode-pylance | IntelliSense and type analysis |
| ms-python.debugpy | Python debugging |
| ms-python.vscode-python-envs | Python environment management |
| ms-toolsai.jupyter | Interactive notebooks |
| charliermarsh.ruff | Python linting and formatting |
| openai.chatgpt | Codex coding agent |
| anthropic.claude-code | Claude Code agent |
| ms-vscode-remote.remote-ssh | Remote server development |

Optional extensions:

- YAML
- Even Better TOML
- GitLens
- SQLTools
- Rust Analyzer
- Docker
- Prettier

Install optional extensions only when required.

## 5. Working with Python and uv

### Open an existing project

    cd ~/dev/my-project
    uv sync --locked
    code .

### Select Python interpreter

Open Command Palette:

    Python: Select Interpreter

Select:

    .venv\Scripts\python.exe

Each project must use its own virtual environment.

### Verify interpreter

    uv run python -c "import sys; print(sys.executable)"

### Run Python

    uv run python main.py

### Run tests

    uv run pytest

### Lint and format

    uv run ruff check .
    uv run ruff format .

Do not create a second virtual environment when uv has already created one.

## 6. Jupyter notebooks

Create a file with the .ipynb extension.

Select the project's virtual environment as the notebook kernel.

Install kernel support if required:

    uv add --dev ipykernel

| Shortcut | Description |
|---|---|
| Shift + Enter | Run cell and advance |
| Ctrl + Enter | Run current cell |
| Alt + Enter | Run cell and insert another |

Recommended practices:

- Use notebooks for research and exploration.
- Move reusable calculations into Python modules.
- Restart the kernel when state becomes inconsistent.
- Shut down unused kernels to release memory.
- Avoid relying on cells executed in an undocumented order.
- Avoid committing notebooks containing sensitive outputs.

## 7. Debugging

| Shortcut | Description |
|---|---|
| F5 | Start debugging |
| Ctrl + F5 | Run without debugging |
| F9 | Toggle breakpoint |
| F10 | Step over |
| F11 | Step into |
| Shift + F11 | Step out |
| Shift + F5 | Stop debugging |

Debugging allows inspection of:

- Local variables
- Call stack
- Expressions
- Runtime exceptions
- Program execution flow

Use conditional breakpoints for loops and large datasets.

Project-specific debug configurations can be stored in .vscode/launch.json.

## 8. Git integration

Open Source Control:

    Ctrl + Shift + G

Common operations:

- Review changed files.
- Compare working files with committed versions.
- Stage selected changes.
- Create commits.
- Switch branches.
- Fetch, pull and push.
- Resolve merge conflicts.

Terminal commands remain useful for explicit control:

    git status
    git diff
    git diff --staged
    git add FILE
    git commit -m "Description"
    git push

Always inspect AI-generated changes before committing.

## 9. Working with multiple projects

Recommended workflow:

- One independent project per VS Code window.
- Open the project root rather than the entire development directory.
- Keep unrelated projects in separate workspaces.
- Use project-specific virtual environments.
- Use multi-root workspaces only when repositories are closely related.

Open another project:

    code -n "$HOME\dev\my-project"

A workspace can be saved using File > Save Workspace As.

## 10. Settings and configuration

### User settings

Apply globally to VS Code.

Command Palette:

    Preferences: Open User Settings (JSON)

Typical Windows location:

    %APPDATA%\Code\User\settings.json

### Workspace settings

Apply only to a particular project.

    .vscode/settings.json

### Other configuration files

| File | Purpose |
|---|---|
| .vscode/settings.json | Project-specific settings |
| .vscode/launch.json | Debugging configuration |
| .vscode/tasks.json | Automated project commands |
| .vscode/extensions.json | Recommended extensions |
| project.code-workspace | Workspace definition |

Commit useful shared project configuration, but avoid storing personal paths or credentials.

## 11. Performance and resource management

Useful Command Palette commands:

- Developer: Open Process Explorer
- Developer: Show Running Extensions
- Developer: Reload Window
- Developer: Restart Extension Host

Useful terminal commands:

    code --status

    Get-Process code

    Get-Process python

    Get-Process node

Common sources of resource consumption:

- Large Python language-server indexes.
- Active Jupyter kernels.
- Multiple VS Code windows.
- Large datasets opened in the editor.
- Running development servers.
- AI agents executing concurrent tasks.
- Large repositories and generated directories.

Exclude unnecessary directories from searches, including:

- .venv
- node_modules
- __pycache__
- .pytest_cache
- .ruff_cache
- Large generated output directories

Disable extensions per workspace when they are not required.

## 12. Codex and Claude Code

Both agents are available inside VS Code.

Recommended development workflow:

1. Define the objective and expected outcome.
2. Provide relevant project context.
3. Ask the agent to inspect the existing code.
4. Request an implementation plan for complex tasks.
5. Implement changes in small steps.
6. Review modified files and diffs.
7. Run tests and validate outputs.
8. Commit verified changes.

Do not allow agents to:

- Commit or expose credentials.
- Execute destructive operations without review.
- Modify unrelated repositories.
- Deploy trading systems without validation.
- Submit live broker orders during testing.
- Change production infrastructure without explicit approval.

Keep research, backtesting, paper trading and live execution clearly separated.

## 13. AI project instructions

Use repository-level documentation to communicate project conventions to coding agents.

| File | Purpose |
|---|---|
| README.md | Project overview and usage |
| AGENTS.md | Instructions for compatible coding agents |
| CLAUDE.md | Claude Code project instructions |
| docs/architecture.md | Architecture and design decisions |

Useful instructions to include:

- Project objectives.
- Technology stack.
- Directory structure.
- Coding standards.
- Dependency management.
- Testing commands.
- Data sources.
- Security constraints.
- Financial calculation assumptions.
- Deployment restrictions.

Avoid duplicating contradictory instructions across files.

## 14. Remote development

Install Remote SSH:

    code --install-extension ms-vscode-remote.remote-ssh

Command Palette:

    Remote-SSH: Connect to Host

Remote SSH requires a working SSH connection to the server.

Once connected, VS Code can open remote directories, edit code, run terminal commands and execute applications on the remote machine.

The local editor remains on Windows while remote execution takes place on Linux.

SSH configuration for the Bluegrey Azure VM is intentionally deferred until required.

## 15. Workspace Trust

VS Code may open unfamiliar projects in Restricted Mode.

Only trust repositories and directories whose contents and origin are understood.

Review unfamiliar scripts, tasks and configuration files before executing them.

Do not disable Workspace Trust globally simply to avoid warnings.

## 16. Troubleshooting

### Python interpreter not detected

Select the project's interpreter manually.

### Import errors

Verify the active environment:

    uv run python -c "import sys; print(sys.executable)"

Synchronize dependencies:

    uv sync

### Notebook kernel missing

    uv add --dev ipykernel

Select the project's kernel again.

### Extension not working

Check Workspace Trust and running extensions.

Reload the VS Code window if necessary.

### Terminal command not recognized

Restart VS Code to reload PATH.

### High memory consumption

Open Process Explorer and identify the responsible process before stopping it.

### Development server still running

Return to its terminal and press Ctrl + C.

## 17. Best practices

- Open individual project roots.
- Use keyboard shortcuts for frequent actions.
- Keep extensions minimal.
- Isolate dependencies per project.
- Use Ruff for Python formatting.
- Inspect Git diffs before committing.
- Maintain useful README and project instructions.
- Review AI-generated code.
- Test financial calculations independently.
- Never expose credentials.
- Keep experimental and production environments separate.

## Documentation

- https://code.visualstudio.com/docs
- https://code.visualstudio.com/docs/python/python-tutorial
- https://code.visualstudio.com/docs/datascience/jupyter-notebooks
- https://code.visualstudio.com/docs/remote/ssh
- https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf
