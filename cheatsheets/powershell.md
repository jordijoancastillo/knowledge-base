# PowerShell — Cheat Sheet

## 1. Navigation

| Command | Description |
|---|---|
| `pwd` | Show current directory |
| `cd ~/dev` | Navigate to development folder |
| `cd ..` | Move up one directory |
| `cd ~` | Return to home directory |
| `ls` | List directory contents |
| `ls -Force` | Include hidden files |
| `tree` | Display directory structure |
| `tree /F` | Display directory structure and files |
| `cls` | Clear terminal |
| `explorer .` | Open current folder in File Explorer |
| `code .` | Open current folder in VS Code |
| `Push-Location` | Save current location |
| `Pop-Location` | Return to saved location |

## 2. File and directory management

| Command | Description |
|---|---|
| `mkdir my-folder` | Create directory |
| `New-Item file.py -ItemType File` | Create file |
| `Get-Content file.txt` | Read file |
| `Get-Content file.log -Tail 20` | Read last 20 lines |
| `Get-Content file.log -Tail 20 -Wait` | Monitor log in real time |
| `Copy-Item source.txt destination.txt` | Copy file |
| `Copy-Item source destination -Recurse` | Copy directory |
| `Move-Item source destination` | Move file or directory |
| `Rename-Item old.txt new.txt` | Rename file |
| `Remove-Item file.txt` | Delete file |
| `Test-Path file.txt` | Check whether path exists |
| `Get-Item file.txt` | Display file information |

Always verify paths before deleting files recursively.

Preview destructive operations using -WhatIf whenever supported.

    Remove-Item my-folder -Recurse -WhatIf

## 3. Finding files and searching content

| Command | Description |
|---|---|
| `Get-ChildItem -Recurse` | List files recursively |
| `Get-ChildItem -Recurse -Filter *.py` | Find Python files |
| `Get-ChildItem -Recurse -Filter *.csv` | Find CSV files |
| `Select-String -Path *.py -Pattern "import"` | Search file content |
| `Get-Command python` | Locate executable |
| `Get-Command uv` | Locate uv executable |
| `where.exe git` | Locate Git executable |
| `Get-History` | Display command history |
| `Get-Help Get-Process -Examples` | Display command examples |

Use where.exe rather than where to avoid PowerShell alias conflicts.

## 4. Processes and system resources

| Command | Description |
|---|---|
| `Get-Process` | List running processes |
| `Get-Process python` | Inspect Python processes |
| `Get-Process node` | Inspect Node.js processes |
| `Get-Process code` | Inspect VS Code processes |
| `Stop-Process -Id 1234` | Stop a specific process |
| `Get-Service` | List Windows services |
| `Get-PSDrive -PSProvider FileSystem` | Inspect storage drives |
| `Get-ComputerInfo` | Display system information |
| `taskmgr` | Open Task Manager |
| `resmon` | Open Resource Monitor |

### Top 10 processes by memory consumption

    Get-Process |
        Sort-Object WorkingSet64 -Descending |
        Select-Object -First 10 Name, Id,
            @{Name="RAM_MB"; Expression={
                [math]::Round($_.WorkingSet64 / 1MB, 1)
            }}

### Available physical memory

    Get-CimInstance Win32_OperatingSystem |
        Select-Object TotalVisibleMemorySize, FreePhysicalMemory

Memory values are reported in kilobytes.

Prefer stopping a specific process by ID rather than stopping every process with the same name.

## 5. Environment variables

| Command | Description |
|---|---|
| `$HOME` | User home directory |
| `$env:USERPROFILE` | Windows user profile |
| `$env:PATH` | Executable search path |
| `$env:TEMP` | Temporary directory |
| `$env:APPDATA` | Roaming application data |
| `$env:LOCALAPPDATA` | Local application data |
| `Get-ChildItem Env:` | List environment variables |
| `$env:MY_VAR = "value"` | Set variable for current session |
| `Remove-Item Env:MY_VAR` | Remove session variable |

Display PATH entries individually:

    $env:PATH -split ";"

Read a persistent user environment variable:

    [Environment]::GetEnvironmentVariable("MY_VAR", "User")

Never commit API keys, passwords or credentials to GitHub.

Environment variables are useful for runtime configuration but are not a secure secrets vault.

Avoid printing or sharing all environment variables when they may contain credentials.

## 6. Network diagnostics

| Command | Description |
|---|---|
| `ipconfig` | Show network configuration |
| `ping github.com` | Test basic connectivity |
| `Resolve-DnsName github.com` | Resolve DNS records |
| `Test-NetConnection github.com -Port 443` | Test HTTPS connectivity |
| `Test-NetConnection SERVER_IP -Port 22` | Test SSH connectivity |
| `Get-NetTCPConnection` | List TCP connections |
| `Get-NetTCPConnection -State Listen` | List listening TCP ports |
| `netstat -ano` | Display connections and process IDs |
| `Invoke-RestMethod URL` | Query an HTTP API |
| `curl.exe URL` | Make HTTP request |

In Windows PowerShell 5.1, curl can be an alias for Invoke-WebRequest. Use curl.exe when you want the actual curl executable.

### Check whether a local development port is occupied

    Get-NetTCPConnection -LocalPort 5173 -ErrorAction SilentlyContinue

### Identify the process using a port

    Get-NetTCPConnection -LocalPort 5173 |
        Select-Object LocalAddress, LocalPort, State, OwningProcess

    Get-Process -Id PROCESS_ID

Replace PROCESS_ID with the actual numeric process ID.

## 7. Software installation — winget

| Command | Description |
|---|---|
| `winget --version` | Check winget version |
| `winget search python` | Search packages |
| `winget list` | List installed applications |
| `winget upgrade` | List available upgrades |
| `winget upgrade --id Git.Git -e` | Upgrade Git |
| `winget uninstall --id PACKAGE.ID -e` | Uninstall application |

Standard installation:

    winget install --id PACKAGE.ID -e --source winget

Specify the winget source when the Microsoft Store source fails.

Review available updates before performing bulk upgrades.

## 8. PowerShell configuration

| Command | Description |
|---|---|
| `$PSVersionTable` | Display PowerShell version |
| `$PROFILE` | Display PowerShell profile location |
| `code $PROFILE` | Edit personal profile |
| `Get-ExecutionPolicy -List` | Inspect execution policies |
| `Get-Alias` | List command aliases |
| `Get-Help COMMAND` | Display command help |

### fnm integration

Add to the PowerShell profile:

    fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression

### Profile execution blocked

On a personal development machine, if appropriate:

    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

Do not override organizational security policies or disable script restrictions unnecessarily.

## 9. Python and uv integration

| Command | Description |
|---|---|
| `uv --version` | Check uv version |
| `uv python list --only-installed` | List installed Python versions |
| `uv sync --locked` | Restore project dependencies |
| `uv run python main.py` | Execute Python script |
| `uv run pytest` | Run project tests |
| `uv tree` | Inspect dependency tree |
| `deactivate` | Leave an activated Python virtual environment |

Manual virtual environment activation:

    .\.venv\Scripts\Activate.ps1

Activation is usually unnecessary when using uv run.

## 10. Node.js integration

| Command | Description |
|---|---|
| `fnm list` | List Node.js versions |
| `fnm current` | Display active version |
| `node --version` | Check Node.js version |
| `npm --version` | Check npm version |
| `npm ci` | Restore project dependencies |
| `npm run dev` | Start development server |
| Ctrl + C | Stop foreground process |

## 11. SSH and remote servers

| Command | Description |
|---|---|
| `ssh -V` | Check SSH version |
| `ssh user@SERVER_IP` | Connect to server |
| `ssh -i KEY_PATH user@SERVER_IP` | Connect with private key |
| `ssh -v user@SERVER_IP` | Debug SSH connection |
| `ssh bluegrey` | Connect using configured alias |
| `Get-ChildItem ~/.ssh -Force` | Inspect SSH directory |

The bluegrey alias requires prior SSH configuration.

Never share private SSH keys.

## 12. Basic scripting

### Variables

    $project = "knowledge-base"
    $location = "$HOME\dev\$project"

### Conditional logic

    if (Test-Path $location) {
        Write-Host "Project exists"
    } else {
        Write-Host "Project not found"
    }

### Loops

    $folders = @("src", "tests", "docs")

    foreach ($folder in $folders) {
        New-Item -ItemType Directory -Path $folder -Force
    }

### Functions

    function Open-Dev {
        Set-Location "$HOME\dev"
    }

### Execute a PowerShell script

    .\script.ps1

### Write output to a file

    Get-Process | Out-File processes.txt

### Export structured data

    Get-Process |
        Select-Object Name, Id, CPU |
        Export-Csv processes.csv -NoTypeInformation

## 13. Useful keyboard shortcuts

| Shortcut | Description |
|---|---|
| Ctrl + C | Interrupt running command |
| Ctrl + L | Clear screen in compatible terminals |
| Tab | Command and path completion |
| Up / Down | Navigate command history |
| Ctrl + R | Search command history with PSReadLine |
| Home / End | Move to beginning or end of line |
| Ctrl + Shift + P | VS Code Command Palette |

Some shortcuts depend on terminal and PSReadLine configuration.

## 14. CMD, PowerShell and Bash comparison

| Task | CMD | PowerShell | Bash |
|---|---|---|---|
| Clear screen | cls | cls | clear |
| List files | dir | ls | ls |
| Current directory | cd | pwd | pwd |
| Home directory | %USERPROFILE% | $HOME | $HOME |
| Read file | type | Get-Content | cat |
| Copy file | copy | Copy-Item | cp |
| Delete file | del | Remove-Item | rm |
| Environment variable | %VAR% | $env:VAR | $VAR |
| Find executable | where | Get-Command | which |

PowerShell aliases can resemble Bash commands, but their behavior and options are not necessarily identical.

## 15. Best practices

- Use PowerShell as the primary Windows development terminal.
- Keep reusable scripts in version-controlled repositories.
- Use explicit paths for important operations.
- Inspect commands generated by AI before executing them.
- Avoid running terminals as administrator unnecessarily.
- Never execute unknown scripts without reviewing their source.
- Avoid exposing credentials in terminal output.
- Stop unused servers and background processes.
- Preview destructive operations before execution.
- Keep configuration simple and reproducible.

## Documentation

- https://learn.microsoft.com/powershell/
- https://learn.microsoft.com/powershell/scripting/learn/
- https://learn.microsoft.com/windows/package-manager/winget/
