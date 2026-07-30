# Agent Token Saver Toolkit

A paste-safe, cross-platform guide that equips AI coding agents with fast local CLI tools, so they run commands instead of burning tokens on slow manual work.

**Available for Windows 10/11, macOS, and Debian/Ubuntu Linux, including WSL. See the platform sections below and run only the parts your machine needs.**

---

## Start here

1. Find your machine in the table below and open that section.
2. Run **Part 1** only. That is the base every machine needs.
3. Come back for Part 2, 3, or 4 later, and only when that machine does that kind of work.

| Your machine | Open this | Steps | Before you paste anything |
| --- | --- | --- | --- |
| Windows 10 or 11 | **[Windows setup](#windows-1011-setup)** | 17 | Open Windows Terminal as Administrator |
| macOS | **[macOS setup](#macos-setup)** | 11 | Nothing special |
| Debian, Ubuntu, or WSL | **[Debian / Ubuntu setup](#debian--ubuntu-and-wsl-setup)** | 8 | Run `sudo -v` on its own first |

---

## Contents

**Read once**

- [Purpose](#purpose)
- [What it is not](#what-it-is-not)
- [The four parts (same idea on every OS)](#the-four-parts-same-idea-on-every-os)
- [Why these tools (read once, then skip)](#why-these-tools-read-once-then-skip)

**Set up a machine**

- [Windows 10/11 setup](#windows-1011-setup)
- [macOS setup](#macos-setup)
- [Debian / Ubuntu (and WSL) setup](#debian--ubuntu-and-wsl-setup)

**Reference**

- [Shared (all platforms)](#shared-all-platforms)
- [Official package references](#official-package-references)
- [License](#license)

---

## Purpose

If you run AI coding or research agents, you have probably watched one waste time and tokens doing work the machine could do instantly: scrolling a huge file instead of searching it, writing a throwaway script to parse a CSV, hunting for a build tool, or re-fetching a dependency it already had. Each of those detours costs money, slows the task, and adds another chance for the run to fail.

This guide removes those detours at the source. It sets up a fresh Windows, macOS, or Debian/Ubuntu machine with one consistent set of fast local tools, then gives your agent an `AGENTS.md` note that tells it the tools exist and when to use them. What you get out of it:

- Lower token cost and faster runs, because the agent calls `rg`, `jq`, and `duckdb` instead of reading and reasoning over raw files.
- Fewer failed steps, because build tools, runtimes, and converters are already installed and on `PATH`.
- Repeatable results across machines and teammates, because everyone starts from the same baseline.
- Less babysitting, because the agent stops reinventing utilities or stopping mid-task to ask you to install something.

You stay in control: the setup is split into parts so you install only what a machine needs, every command block is plain ASCII you can read before pasting, and no model runtime is bundled.

## What it is not

This is a reviewed reference you run section by section, not a script to execute blindly. Read each block before pasting, and skip parts a machine does not need.

---

## The four parts (same idea on every OS)

Run Part 1 on every machine. Add the later parts only when that machine actually does that kind of work.

- Part 1: package manager, fast CLI tools every agent uses (`rg`, `fd`, `jq`, `duckdb`, `bat`, etc.), Git and Subversion, and Python/Node/uv.
- Part 2: .NET 10 SDK and build tools. Windows also gets Visual Studio Build Tools and .NET Framework packs.
- Part 3: Playwright, Lighthouse, HTML/CSS/MD linters, a browser, and optional read-only security scanners.
- Part 4: optional extras, maintenance, GUI apps, database clients, and Windows-only Hyper-V, WSL, and Windows Sandbox.

## Why these tools (read once, then skip)

| Job | Reach for | Part |
| --- | --- | --- |
| Search code / specs / logs | rg, fd | 1 |
| Pattern-aware code search/edit | sg (ast-grep) | 1 |
| Bulk text replace | sd | 1 |
| JSON / YAML | jq, yq, jc | 1 |
| CSV / Excel / big exports | duckdb, qsv, csvkit, vd, sqlite-utils | 1 |
| Markdown / docs | glow, bat, pandoc | 1 |
| PDF / image / media | poppler, exiftool, imagemagick, tesseract, ffmpeg | 1 |
| Move outputs to cloud | rclone, rsync | 1 |
| Map a big repo | graphify . | 1 |
| Task runner / file-watch | just, watchexec | 1 |
| .NET build/test | dotnet, MSBuild / VS Build Tools, dotnet global tools | 2 |
| Website checks | curl, Playwright, Lighthouse, htmlhint, stylelint | 3 |
| Safe security checks | nuclei, trivy, nmap (only on systems you control) | 3 |

---

## Windows 10/11 setup

Do this on every Windows machine.

**How these blocks are written to paste cleanly.** Every line in the PowerShell blocks below is a complete command on its own. No line leaves a bracket, brace, or quote open, so the console never drops into the `>>` continuation prompt, which is where pasted text gets mangled or executed half-finished. If a block still misbehaves, save it as `setup.ps1` and run `.\setup.ps1` instead of pasting.

This Windows setup has 17 numbered steps (Step 1 of 17 to Step 17 of 17), shown on every heading below. The table maps them to capabilities. Run the essential steps first; add the rest only when the machine needs that capability.

| Blocks | Need | What it installs or checks |
| --- | --- | --- |
| W0 | Essential | Confirms admin shell, WinGet, and script policy. |
| W1 | Essential | Installs shell, terminal, editor, Git, SVN clients, Python, uv, Node, Rust, Go, CMake, and Ninja. |
| W2 | Essential | Installs Scoop and fast CLI tools for search, data, docs, media, and transfer. |
| W3 | Essential | Installs uv tools, Graphify, parsing libraries, and Excel support. |
| W4 | Usually needed | Configures rclone for cloud transfer. Skip if the machine never uploads outputs. |
| W5 | Essential | Verifies the installed essentials in a fresh terminal. |
| W6-W9 | Need for .NET | Installs .NET 10 SDK/runtime, Visual Studio Build Tools, every .NET Framework pack from 2.0 to 4.8.1, and .NET global tools. |
| W10-W11b | Need for web/QA/security checks | Installs Node QA tools, browser tooling, Trivy, Nuclei, and Nmap. |
| W12-W13b | Optional | Installs WSL, Hyper-V, Windows Sandbox, GUI/database tools, and optional JDK. |
| W14 | Maintenance | Updates installed tools later. |

**Jump to a step**

| Step | Block | What it does | Need | Run as |
| --- | --- | --- | --- | --- |
| [Step 1](#step-1-of-17---essential-admin-w0---confirm-elevation-winget-execution-policy) | W0 | Confirm elevation, WinGet, execution policy | Essential | Admin |
| [Step 2](#step-2-of-17---essential-admin-w1---core-machine-wide-packages-shell-editor-git-runtimes) | W1 | Core machine-wide packages (shell, editor, Git, runtimes) | Essential | Admin |
| [Step 3](#step-3-of-17---essential-user-w2---scoop-then-fast-cli-tools) | W2 | Scoop, then fast CLI tools | Essential | User |
| [Step 4](#step-4-of-17---essential-user-w3---python-tools-via-uv-graphify-parsing-libraries) | W3 | Python tools via uv, Graphify, parsing libraries | Essential | User |
| [Step 5](#step-5-of-17---recommended-user-w4---configure-rclone-direct-cloud-upload-no-mcp-needed) | W4 | Configure rclone | Recommended | User |
| [Step 6](#step-6-of-17---essential-user-w5---verify-the-essentials-open-a-brand-new-terminal-first) | W5 | Verify the essentials | Essential | User |
| [Step 7](#step-7-of-17---required-for-net-admin-w6---net-10-sdk--desktop-runtime) | W6 | .NET 10 SDK + Desktop Runtime | Required for .NET | Admin |
| [Step 8](#step-8-of-17---required-for-windows-netnative-builds-admin-w7---visual-studio-build-tools) | W7 | Visual Studio Build Tools | Required for .NET / native builds | Admin |
| [Step 9](#step-9-of-17---required-for-legacy-net-framework-admin-w8---net-framework-developer-pack--locate-msbuild) | W8 | .NET Framework developer pack + locate MSBuild | Required for legacy .NET | Admin |
| [Step 10](#step-10-of-17---required-for-net-user-w9---net-global-tools--persist-path) | W9 | .NET global tools + persist PATH | Required for .NET | User |
| [Step 11](#step-11-of-17---required-for-webqa-user-w10---node--pnpm-website-qa-tools) | W10 | Node / pnpm website QA tools | Required for web/QA | User |
| [Step 12](#step-12-of-17---required-for-webqasecurity-admin-w11a---browser--trivy) | W11a | Browser + Trivy | Required for web/QA/security | Admin |
| [Step 13](#step-13-of-17---optional-security-checks-user-w11b---nuclei-via-go--nmap) | W11b | Nuclei (via Go) + Nmap | Optional security checks | User |
| [Step 14](#step-14-of-17---optional-windows-features-admin-w12---wsl-hyper-v-and-windows-sandbox) | W12 | WSL, Hyper-V, and Windows Sandbox | Optional Windows features | Admin |
| [Step 15](#step-15-of-17---optional-guidatabase-tools-admin-w13---extra-gui-database-and-remote-tools) | W13 | Extra GUI, database, and remote tools | Optional | Admin |
| [Step 16](#step-16-of-17---optional-java-admin-w13b---jdk-21) | W13b | JDK 21 | Optional Java | Admin |
| [Step 17](#step-17-of-17---maintenance-w14---update-everything-later) | W14 | Update everything later | Maintenance | Either |

---

<br>

### Part 1 - core tools and runtimes

---

<br>

#### Step 1 of 17 - [Essential] Admin W0 - confirm elevation, WinGet, execution policy

Checks that you are in the right shell before installing anything. This avoids partial installs caused by missing admin rights or blocked scripts.

<br>

```powershell
# Open Windows Terminal as Administrator, then paste this whole block.
$admin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
if (-not $admin) { Write-Host "NOT elevated. Close this and reopen Windows Terminal as Administrator." -ForegroundColor Red } else { Write-Host "Elevated. Good to go." -ForegroundColor Green }

# WinGet must exist first (present on current Windows 10/11).
winget --version
winget source update

# If winget is missing, install "App Installer" from the Store, then reopen this window:
# start ms-windows-store://pdp/?ProductId=9NBLGGH4NNS1

# Allow local scripts for this user (needed later by Scoop in the User lane).
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

<br>

---

<br>

#### Step 2 of 17 - [Essential] Admin W1 - core machine-wide packages (shell, editor, Git, runtimes)

Installs the base Windows tools most agents expect, including PowerShell, Terminal, VS Code, Git, the Subversion clients, Python, uv, Node, Rust, Go, CMake, and Ninja. Git is installed on its own line so it does not add the Explorer right-click menu.

<br>

```powershell
# Installs machine-wide (--scope machine) where the manifest allows, and retries per-user otherwise.
# Shell, terminal, editor, source control, archiver, Unix-style commands, notes reader.
$WinGet = 'Microsoft.PowerShell','Microsoft.WindowsTerminal','Microsoft.VisualStudioCode','GitHub.cli','7zip.7zip','Microsoft.Coreutils','Obsidian.Obsidian'
# Language runtimes + native build base (no .NET here - that is Part 2).
$WinGet += 'Python.Python.3.14','Python.Launcher','astral-sh.uv','OpenJS.NodeJS.LTS','Rustlang.Rustup','GoLang.Go','Kitware.CMake','Ninja-build.Ninja'
# Subversion clients: the command-line client plus the Explorer shell extension.
$WinGet += 'Slik.Subversion','TortoiseSVN.TortoiseSVN'
foreach ($id in $WinGet) { Write-Host "==> $id" -ForegroundColor Cyan; winget install -e --id $id --scope machine --accept-package-agreements --accept-source-agreements --disable-interactivity; if ($LASTEXITCODE -ne 0) { Write-Host "   retry per-user: $id" -ForegroundColor Yellow; winget install -e --id $id --accept-package-agreements --accept-source-agreements --disable-interactivity } }

# Git is installed on its own line so it does NOT add the Explorer right-click menu.
# /COMPONENTS is an explicit list, so leaving out 'ext' drops "Open Git Bash here" and "Open Git GUI here".
winget install -e --id Git.Git --scope machine --accept-package-agreements --accept-source-agreements --override "/VERYSILENT /NORESTART /NOCANCEL /SP- /COMPONENTS=gitlfs,assoc,assoc_sh,scalar,windowsterminal"
```

<br>

**Git installs without the right-click menu.** The Git for Windows installer normally adds "Open Git Bash here" and "Open Git GUI here" to the Explorer context menu. The separate Git line above leaves those out by naming the components to keep and omitting `ext`. If Git is already on the machine with those entries, remove it and install again so the new component list applies:

<br>

```powershell
winget uninstall -e --id Git.Git
winget install -e --id Git.Git --scope machine --accept-package-agreements --accept-source-agreements --override "/VERYSILENT /NORESTART /NOCANCEL /SP- /COMPONENTS=gitlfs,assoc,assoc_sh,scalar,windowsterminal"
```

<br>

TortoiseSVN still adds its own Explorer menu. That is the whole point of a shell-extension SVN client, so it is left alone.

<br>

**Node and npm come from one package.** `OpenJS.NodeJS.LTS` installs or upgrades Node.js LTS, and npm ships inside it. Do not install a separate `node` or `npm` package, and avoid `OpenJS.NodeJS`, which tracks the non-LTS Current release. To upgrade Node later, run the same line again:

<br>

```powershell
winget install -e --id OpenJS.NodeJS.LTS --accept-package-agreements --accept-source-agreements
```

<br>

Close and reopen PowerShell, then check what you actually got. Read the real output rather than trusting a version written in a guide, because both Node and npm move on their own schedule:

<br>

```powershell
node --version
npm --version
where.exe node
where.exe npm
```

<br>

---

<br>

#### Step 3 of 17 - [Essential] User W2 - Scoop, then fast CLI tools

Adds the fast command-line tools agents use for search, data handling, docs, media, and transfer. Run this in a normal user shell because Scoop should not run elevated.

<br>

```powershell
# Run in a NORMAL window. Scoop installs per-user and refuses to run elevated.
if (-not (Get-Command scoop -ErrorAction SilentlyContinue)) { irm get.scoop.sh | iex }
scoop update
scoop bucket add extras 2>$null
scoop update

# search / find / replace / structural search, then json / yaml / csv / sql / data
$Scoop = 'ripgrep','fd','sd','ast-grep','jq','yq','duckdb','qsv','miller','sqlite','bat','fzf','glow'
# speed / counting / diff / task runner / watch
$Scoop += 'hyperfine','tokei','cloc','delta','just','watchexec'
# GNU userland + transfer (curl.exe already ships with Windows)
$Scoop += 'wget','grep','sed','gawk','make','tree','less','rclone'
# docs / images / media extraction
$Scoop += 'poppler','ffmpeg','exiftool','imagemagick','ghostscript','tesseract','pandoc'
foreach ($p in $Scoop) { Write-Host "==> scoop install $p" -ForegroundColor Cyan; scoop install $p }

# Ensure the Rust toolchain is usable after the WinGet rustup install.
if (Get-Command rustup -ErrorAction SilentlyContinue) { rustup default stable }

# Note: a fully working rsync on Windows is easiest inside WSL (Part 4). Scoop 'rsync' exists but is limited.
```

<br>

---

<br>

#### Step 4 of 17 - [Essential] User W3 - Python tools via uv, Graphify, parsing libraries

Installs isolated Python CLI tools and parsing libraries so agents can inspect repos, spreadsheets, HTML, JSON, and reports without recreating one-off scripts.

<br>

```powershell
# uv-managed CLI tools are isolated. Put uv's tool bin dir on PATH before calling installed tools.
$uvBin = (uv tool dir --bin).Trim()
$cur = [Environment]::GetEnvironmentVariable('PATH','User')
if ($cur -notlike "*$uvBin*") { [Environment]::SetEnvironmentVariable('PATH', "$cur;$uvBin", 'User') }
$env:PATH = "$env:PATH;$uvBin"
uv tool update-shell 2>$null
uv tool install graphifyy        # PyPI package is 'graphifyy'; the command is 'graphify'
graphify install                 # registers the /graphify skill with your AI assistant
uv tool install visidata         # provides 'vd'
uv tool install csvkit           # provides csvstat, csvcut, csvgrep
uv tool install jc               # turn CLI output into JSON
uv tool install sqlite-utils     # CSV/JSON <-> SQLite for agents
uv tool install httpie
uv tool install ruff
uv tool install pre-commit
uv tool install yamllint
uv tool install sqlfluff
uv tool install codespell

# Common Python libraries for agent-side parsing / reporting.
# 'py -3' uses the newest Python 3 the launcher knows about, so this works whatever version you installed.
py -3 -m pip install --user --upgrade pip
py -3 -m pip install --user --upgrade pandas openpyxl requests beautifulsoup4 lxml html5lib rich pytest pytest-cov python-dotenv markdownify

# Excel without launching Excel. Useful for action plans, inventories, and reports.
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted -ErrorAction SilentlyContinue
Install-Module ImportExcel -Scope CurrentUser -Force -AllowClobber

# PowerShell gotcha: run 'graphify .'  (NOT '/graphify .'  - a leading / is read as a path).
```

<br>

---

<br>

#### Step 5 of 17 - [Recommended] User W4 - configure rclone (direct cloud upload, no MCP needed)

Sets up cloud transfer for moving outputs without browser clicks or custom API scripts. Skip it on machines that never upload generated files.

<br>

```powershell
# Why: rclone gives agents a one-command path to cloud storage (Google Drive, S3, OneDrive,
# etc.) with no API/MCP plumbing and no giant zips. See the rclone section below for the full
# interactive walkthrough. Quick start:
rclone config            # create a remote, e.g. name it 'gdrive'
rclone listremotes       # confirm it exists
# rclone copy "D:\project\out" gdrive:project/out -P
# rclone sync "D:\project\out" gdrive:project/out --dry-run
```

<br>

---

<br>

#### Step 6 of 17 - [Essential] User W5 - verify the essentials (open a brand-new terminal first)

Confirms the tools are reachable from a fresh terminal. This catches PATH problems before an agent depends on the setup.

<br>

```powershell
$tools = 'pwsh','wt','code','git','svn','gh','rg','fd','sd','sg','jq','yq','duckdb','qsv','mlr','csvstat','bat','fzf','glow','just','jc','watchexec','python','py','uv','graphify','go','rustup','rustc','cargo','node','npm','npx','cmake','ninja','rclone','curl.exe','wget','sqlite3'
foreach ($t in $tools) { $c = Get-Command $t -ErrorAction SilentlyContinue; if ($c) { "OK   $t -> $($c.Source)" } else { "MISS $t" } }
node --version; uv --version
graphify --help | Select-Object -First 3
if (Get-Module -ListAvailable -Name ImportExcel) { 'OK   ImportExcel module' } else { 'MISS ImportExcel module' }
```

<br>

---

<br>

### Part 2 - .NET development

Skip this part entirely on machines that never build .NET.

Between them, Steps 7 to 9 cover every .NET version from 2.0 to 10. Use this to find the one you need:

| .NET version you need | Where it comes from | Step |
| --- | --- | --- |
| .NET Framework 2.0 and 3.0 | Included in the 3.5 Windows feature. There is no separate install. | 9 |
| .NET Framework 3.5 | Windows feature `NetFx3` to run it, `Microsoft.Net.Component.3.5.DeveloperTools` to build against it | 9 and 8 |
| .NET Framework 4.6.2 | `Microsoft.Net.Component.4.6.2.TargetingPack`, or the standalone Developer Pack | 8 and 9 |
| .NET Framework 4.7 and 4.7.1 | `Microsoft.Net.ComponentGroup.4.6.2-4.7.1.DeveloperTools` | 8 |
| .NET Framework 4.7.2 | `Microsoft.Net.Component.4.7.2.TargetingPack` | 8 |
| .NET Framework 4.8 and 4.8.1 | `Microsoft.Net.Component.4.8.SDK` and `4.8.1.SDK`, plus both targeting packs | 8 |
| .NET 10 | `Microsoft.DotNet.SDK.10`. The SDK is the developer kit, so no targeting pack is needed. | 7 |

---

<br>

#### Step 7 of 17 - [Required for .NET] Admin W6 - .NET 10 SDK + Desktop Runtime

Installs modern .NET runtime support for building and running .NET projects. Skip it if this machine will not work on .NET repositories.

<br>

```powershell
# The Desktop Runtime is what lets you RUN WPF / WinForms apps.
$Net = 'Microsoft.DotNet.SDK.10','Microsoft.DotNet.DesktopRuntime.10'
# If you also build .NET 8 targets:
# $Net += 'Microsoft.DotNet.SDK.8'
foreach ($id in $Net) { Write-Host "==> $id" -ForegroundColor Cyan; winget install -e --id $id --scope machine --accept-package-agreements --accept-source-agreements --disable-interactivity; if ($LASTEXITCODE -ne 0) { Write-Host "   retry per-user: $id" -ForegroundColor Yellow; winget install -e --id $id --accept-package-agreements --accept-source-agreements --disable-interactivity } }
```

<br>

**NuGet, and packages a build says are missing.** The .NET SDK already contains NuGet, so `dotnet restore`, `dotnet build`, and `dotnet nuget` work with no extra install. There is no separate ".NET 10 developer pack" either. On modern .NET the SDK *is* the developer kit, unlike .NET Framework, which needs the targeting packs in Step 9.

Names such as `System.Security.Cryptography.Pkcs` or `NETStandard.Library` are NuGet packages, not machine installs. A build cannot find them because the project has not restored them, so fix that with a restore rather than a winget install:

<br>

```powershell
dotnet nuget list source     # confirm nuget.org is listed and enabled
dotnet restore               # run inside the project or solution folder
```

<br>

Install the standalone NuGet command-line tool only when a legacy `packages.config` project or an old script calls `nuget.exe` directly:

<br>

```powershell
winget install -e --id Microsoft.NuGet --accept-package-agreements --accept-source-agreements
```

<br>

---

<br>

#### Step 8 of 17 - [Required for Windows .NET/native builds] Admin W7 - Visual Studio Build Tools

Adds MSBuild, C++ tools, Windows SDKs, and every .NET Framework targeting pack from 3.5 to 4.8.1. Skip it outside Windows build machines.

Name each targeting pack you want. Adding only a workload, even with `--includeRecommended`, installs MSBuild but leaves the older targeting packs out, so a `net462` build still fails afterwards.

<br>

```powershell
# MSBuild + C++ + .NET + web build workloads, plus .NET Framework targeting packs 3.5 through 4.8.1.
# Component IDs use the documented Microsoft.Net.Component.* names. Single logical line so paste never breaks.
# Workload alone is not enough: 'ManagedDesktopBuildTools --includeRecommended' does NOT bring the
# 4.6.2 targeting pack, which is why a net462 build can still fail after a "successful" install.
winget install -e --id Microsoft.VisualStudio.2022.BuildTools --accept-package-agreements --accept-source-agreements --override "--quiet --wait --norestart --nocache --add Microsoft.VisualStudio.Workload.MSBuildTools --add Microsoft.VisualStudio.Workload.ManagedDesktopBuildTools --add Microsoft.VisualStudio.Workload.NetWebBuildTools --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.NuGet.BuildTools --add Microsoft.VisualStudio.Component.Roslyn.Compiler --add Microsoft.VisualStudio.Component.Windows11SDK.26100 --add Microsoft.Net.Component.3.5.DeveloperTools --add Microsoft.Net.Component.4.6.2.TargetingPack --add Microsoft.Net.ComponentGroup.4.6.2-4.7.1.DeveloperTools --add Microsoft.Net.Component.4.7.2.TargetingPack --add Microsoft.Net.Component.4.8.SDK --add Microsoft.Net.Component.4.8.TargetingPack --add Microsoft.Net.Component.4.8.1.SDK --add Microsoft.Net.Component.4.8.1.TargetingPack"
```

<br>

---

<br>

#### Step 9 of 17 - [Required for legacy .NET Framework] Admin W8 - .NET Framework developer pack + locate MSBuild

Enables the .NET Framework 2.0/3.0/3.5 runtime, adds the 4.x developer packs, and shows where MSBuild lives. Use it for older net2x, net3x, and net4x projects; skip it for modern-only .NET work.

<br>

```powershell
# FACTS to save guesswork:
#  - The .NET Framework 4.x RUNTIME is cumulative and in-place: a newer 4.x runtime runs older 4.x apps.
#    You do NOT need separate runtimes for 4.5 / 4.6 / 4.7.
#  - .NET Framework 2.0 and 3.0 are NOT separate downloads. They ship inside the 3.5 Windows feature.
#  - To BUILD against an old target you need that version's TARGETING pack / Developer Pack.
#    W7 above installs the documented VS component IDs for 3.5, 4.6.2 to 4.7.1, 4.7.2, 4.8, and 4.8.1.
#  - 4.5.2, 4.6, and 4.6.1 are out of support. 4.6.2 reaches end of support on 2027-01-12.

# .NET Framework 2.0 / 3.0 / 3.5 runtime is a Windows feature, not a winget package.
# Enabling 3.5 also gives you 2.0 and 3.0. Needs internet or Windows install media for the payload.
Enable-WindowsOptionalFeature -Online -FeatureName NetFx3 -All -NoRestart
Get-WindowsOptionalFeature -Online -FeatureName NetFx3 | Select-Object FeatureName, State

# General .NET Framework 4.x Developer Pack (latest = 4.8.1 reference assemblies + IntelliSense).
winget show -e --id Microsoft.DotNet.Framework.DeveloperPack_4
winget install -e --id Microsoft.DotNet.Framework.DeveloperPack_4 --accept-package-agreements --accept-source-agreements

# 4.6.2 Developer Pack (for legacy net462 projects).
winget install -e --id Microsoft.DotNet.Framework.DeveloperPack.4.6 --accept-package-agreements --accept-source-agreements

# 4.5.x (EOL) - install ONLY if a project truly targets 4.5/4.5.1/4.5.2:
# winget install -e --id Microsoft.DotNet.Framework.DeveloperPack.4.5 --accept-package-agreements --accept-source-agreements

# What is actually on the machine: targeting packs, Framework runtimes, and modern .NET SDKs.
Get-ChildItem 'C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework' -Directory | Select-Object -ExpandProperty Name
Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP' | Select-Object -ExpandProperty PSChildName
dotnet --list-sdks

# MSBuild is usually off PATH. Teach agents this lookup instead of guessing locations:
$vswhere = "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe"
$MSBuild = if (Test-Path $vswhere) { & $vswhere -latest -products * -requires Microsoft.Component.MSBuild -find 'MSBuild\**\Bin\MSBuild.exe' | Select-Object -First 1 } else { $null }
$MSBuild
if ($MSBuild) { & $MSBuild -version }

# Prove a targeting pack actually landed. A Build Tools install can report success and still
# skip a pack you never named, so check the exact version your project targets. Expect True.
Test-Path "${env:ProgramFiles(x86)}\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.6.2"
Test-Path "${env:ProgramFiles(x86)}\Reference Assemblies\Microsoft\Framework\.NETFramework\v3.5"
```

<br>

---

<br>

#### Step 10 of 17 - [Required for .NET] User W9 - .NET global tools + persist PATH

Installs common .NET CLI helpers and persists the tool path. This lets agents inspect, format, update, and report on .NET projects.

<br>

```powershell
# 'dotnet format' ships inside the SDK since .NET 6; no separate global tool is needed.
dotnet tool install --global dotnet-ef
dotnet tool install --global dotnet-outdated-tool
dotnet tool install --global dotnet-reportgenerator-globaltool
dotnet tool install --global dotnet-script

$tools = "$env:USERPROFILE\.dotnet\tools"
$cur = [Environment]::GetEnvironmentVariable('PATH','User')
if ($cur -notlike "*$tools*") { [Environment]::SetEnvironmentVariable('PATH', "$cur;$tools", 'User') }
$env:PATH = "$env:PATH;$tools"
dotnet --list-sdks
```

<br>

---

<br>

### Part 3 - web / front-end QA + safe scanners

Skip on machines that never touch websites.

---

<br>

#### Step 11 of 17 - [Required for web/QA] User W10 - Node / pnpm website QA tools

Installs front-end linters, local servers, Lighthouse, and Playwright packages. Skip it on machines that will not inspect websites or JavaScript projects.

<br>

```powershell
# The npm line is kept single (PowerShell has no backslash line-continuation).
npm install -g pnpm typescript ts-node eslint prettier htmlhint stylelint markdownlint-cli2 serve http-server npm-check-updates lighthouse @lhci/cli playwright @playwright/test

# Browser engines for Playwright checks.
npx playwright install
```

<br>

---

<br>

#### Step 12 of 17 - [Required for web/QA/security] Admin W11a - browser + Trivy

Adds Chrome for browser checks and Trivy for local dependency/container scanning. Use scanners only on systems you own or are authorized to test.

<br>

```powershell
# Chrome drives Lighthouse and manual page checks. Trivy scans dependencies, images, and configs.
$Web = 'Google.Chrome','AquaSecurity.Trivy'
foreach ($id in $Web) { Write-Host "==> $id" -ForegroundColor Cyan; winget install -e --id $id --scope machine --accept-package-agreements --accept-source-agreements --disable-interactivity; if ($LASTEXITCODE -ne 0) { Write-Host "   retry per-user: $id" -ForegroundColor Yellow; winget install -e --id $id --accept-package-agreements --accept-source-agreements --disable-interactivity } }
```

<br>

---

<br>

#### Step 13 of 17 - [Optional security checks] User W11b - Nuclei (via Go) + Nmap

Adds lightweight security inspection tools for approved targets. Skip this on machines that do not do security or website checks.

<br>

```powershell
# Nuclei builds cleanly from Go on Windows; that is more reliable than its winget packaging.
$goBin = "$env:USERPROFILE\go\bin"
$cur = [Environment]::GetEnvironmentVariable('PATH','User')
if ($cur -notlike "*$goBin*") { [Environment]::SetEnvironmentVariable('PATH', "$cur;$goBin", 'User') }
$env:PATH = "$env:PATH;$goBin"
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
nuclei -update-templates

scoop install nmap
# Only scan systems you own or are explicitly authorized to test.
```

<br>

---

<br>

### Part 4 - optional extras and maintenance

Pick individually. Includes the Windows-only VM / container features.

---

<br>

#### Step 14 of 17 - [Optional Windows features] Admin W12 - WSL, Hyper-V, and Windows Sandbox

Enables Windows isolation and Linux compatibility features where the Windows edition supports them. Skip it if you do not need WSL, VMs, or Sandbox.

<br>

```powershell
# WSL works on Windows Home/Pro/Enterprise. Hyper-V and Windows Sandbox require Pro/Enterprise/Education
# and virtualization enabled in BIOS/UEFI. Each feature can need a reboot; -NoRestart defers it.
$caption = (Get-CimInstance Win32_OperatingSystem).Caption
$caption

# WSL: real Linux userland (gives agents a real rsync). Also enables VirtualMachinePlatform.
wsl --install -d Ubuntu
wsl --update

# Hyper-V + Windows Sandbox: skip automatically on Windows Home.
if ($caption -match 'Pro|Enterprise|Education') { Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All -NoRestart; Enable-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM -All -NoRestart } else { Write-Host "Skipping Hyper-V and Windows Sandbox: this Windows edition is not Pro/Enterprise/Education." -ForegroundColor Yellow }

# Reboot once to finish enabling all selected features:
# Restart-Computer
# After Ubuntu first-run, open it and paste the Debian/Ubuntu section of this page inside WSL.
```

<br>

---

<br>

#### Step 15 of 17 - [Optional GUI/database tools] Admin W13 - extra GUI, database, and remote tools

Installs heavier desktop helpers for database, remote access, signing, and manual inspection work. Skip it on lean agent machines.

<br>

```powershell
# DBeaver covers PG, Firebird, SQLite, and MSSQL in one client.
$Gui = 'DBeaver.DBeaver.Community','DBBrowserForSQLite.DBBrowserForSQLite','WinMerge.WinMerge','Microsoft.PowerToys'
# Gpg4win signs and handles SVN auth. WinSCP is a scriptable SFTP/SCP GUI. PuTTY brings plink and pscp.
# Tailscale reaches a homelab or NAS over a mesh VPN.
$Gui += 'GnuPG.Gpg4win','WinSCP.WinSCP','PuTTY.PuTTY','Tailscale.Tailscale'
foreach ($id in $Gui) { Write-Host "==> $id" -ForegroundColor Cyan; winget install -e --id $id --scope machine --accept-package-agreements --accept-source-agreements --disable-interactivity; if ($LASTEXITCODE -ne 0) { Write-Host "   retry per-user: $id" -ForegroundColor Yellow; winget install -e --id $id --accept-package-agreements --accept-source-agreements --disable-interactivity } }
# Azure Data Studio was retired on 2026-02-28. Use DBeaver above, or VS Code with the 'mssql' extension.
# Extra agent helpers via Scoop (User lane): scoop install rga gron dasel
```

<br>

---

<br>

#### Step 16 of 17 - [Optional Java] Admin W13b - JDK 21

Installs Java only when a project needs it. Keeping it optional avoids adding a runtime most repositories do not use.

<br>

```powershell
# Install only when a project needs Java. JDK 21 is the safe cross-platform LTS baseline;
# Microsoft.OpenJDK.25 (newer LTS) is also on WinGet if a project asks for it.
winget install -e --id Microsoft.OpenJDK.21 --accept-package-agreements --accept-source-agreements --disable-interactivity
java --version
```

<br>

---

<br>

#### Step 17 of 17 - [Maintenance] W14 - update everything later

Updates package managers, CLI tools, scanners, runtimes, and .NET global tools. Run it later to keep an existing setup current.

<br>

```powershell
# Admin lane
winget source update
winget upgrade --all --include-unknown --accept-package-agreements --accept-source-agreements
if (Get-Command wsl -ErrorAction SilentlyContinue) { wsl --update }

# User lane - guarded so the block is safe even if only Part 1 was installed.
if (Get-Command scoop -ErrorAction SilentlyContinue) { scoop update; scoop update * }
if (Get-Command uv -ErrorAction SilentlyContinue) { uv tool upgrade --all }
if (Get-Command go -ErrorAction SilentlyContinue) { go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest }
if (Get-Command nuclei -ErrorAction SilentlyContinue) { nuclei -update-templates }
if (Get-Command trivy -ErrorAction SilentlyContinue) { trivy --download-db-only }
if (Get-Command npm -ErrorAction SilentlyContinue) { npm update -g }
if (Get-Command rustup -ErrorAction SilentlyContinue) { rustup update }
if (Get-Command dotnet -ErrorAction SilentlyContinue) { foreach ($t in 'dotnet-ef','dotnet-outdated-tool','dotnet-reportgenerator-globaltool','dotnet-script') { dotnet tool update --global $t 2>$null } }
```

<br>

---

## macOS setup

This macOS setup has 11 numbered steps (Step 1 of 11 to Step 11 of 11), shown on every heading below. Run the essential steps first; add the rest only when the machine needs that capability.

| Block | Need | What it installs or checks |
| --- | --- | --- |
| M0 | Essential | Installs Apple command-line tools and Homebrew. |
| M1 | Essential | Installs core CLI tools, Git, Subversion, Python, uv, Node, editor, and notes app. |
| M2 | Essential | Installs uv tools, Graphify, and the agent Python environment. |
| M3 | Usually needed | Configures rclone for cloud transfer. Skip if the machine never uploads outputs. |
| M4 | Essential | Verifies the installed essentials in a fresh terminal. |
| M5 | Need for .NET | Installs the .NET SDK and .NET global tools. |
| M6 | Need for web/QA/security checks | Installs Chrome, Nuclei, Trivy, Nmap, Playwright, Lighthouse, and linters. |
| M7 | Optional | Installs JDK, Go, Rust, and PowerShell. |
| M8 | Optional | Installs heavier docs, image, OCR, and media tools. |
| M9 | Optional | Installs zsh completions and highlighting. |
| M10 | Maintenance | Updates installed tools later. |

**Jump to a step**

| Step | Block | What it does | Need |
| --- | --- | --- | --- |
| [Step 1](#step-1-of-11---essential-m0---xcode-command-line-tools-then-homebrew) | M0 | Xcode Command Line Tools, then Homebrew | Essential |
| [Step 2](#step-2-of-11---essential-m1---core-cli-and-development-baseline) | M1 | Core CLI and development baseline | Essential |
| [Step 3](#step-3-of-11---essential-m2---python-tools-via-uv-graphify-agent-venv) | M2 | Python tools via uv, Graphify, agent venv | Essential |
| [Step 4](#step-4-of-11---recommended-m3---configure-rclone) | M3 | Configure rclone | Recommended |
| [Step 5](#step-5-of-11---essential-m4---verify-the-essentials-new-terminal-first) | M4 | Verify the essentials | Essential |
| [Step 6](#step-6-of-11---required-for-net-m5---net-sdk--global-tools) | M5 | .NET SDK + global tools | Required for .NET |
| [Step 7](#step-7-of-11---required-for-webqasecurity-m6---browser-scanners-node-qa-tools) | M6 | Browser, scanners, Node QA tools | Required for web/QA/security |
| [Step 8](#step-8-of-11---optional-runtimes-m7---jdk-go-rust-powershell) | M7 | JDK, Go, Rust, PowerShell | Optional runtimes |
| [Step 9](#step-9-of-11---optional-mediadocs-m8---docs-image-ocr-and-media-tools) | M8 | Docs, image, OCR, and media tools | Optional media/docs |
| [Step 10](#step-10-of-11---optional-shell-comfort-m9---zsh-completions-and-highlighting) | M9 | Zsh completions and highlighting | Optional shell comfort |
| [Step 11](#step-11-of-11---maintenance-m10---update-everything-later) | M10 | Update everything later | Maintenance |

---

<br>

### Part 1 - core tools and runtimes

---

<br>

#### Step 1 of 11 - [Essential] M0 - Xcode Command Line Tools, then Homebrew

Installs Apple's command-line tools and Homebrew, the base package manager for the rest of the macOS setup.

<br>

```bash
# 1) Apple command-line tools (compilers, git, make).
xcode-select --install 2>/dev/null || true

# 2) Homebrew if missing.
if ! command -v brew >/dev/null 2>&1; then
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
fi

# 3) Put brew on PATH for Apple Silicon or Intel, now and for future shells.
if [ -x /opt/homebrew/bin/brew ]; then BREW=/opt/homebrew/bin/brew; else BREW=/usr/local/bin/brew; fi
eval "$($BREW shellenv)"
grep -q 'brew shellenv' ~/.zprofile 2>/dev/null || echo 'eval "$('"$BREW"' shellenv)"' >> ~/.zprofile
brew update
```

<br>

---

<br>

#### Step 2 of 11 - [Essential] M1 - core CLI and development baseline

Installs the core macOS tools agents need for search, data, docs, builds, Git, Python, uv, Node, transfer, and editor use.

<br>

```bash
# Backslash line-continuation is valid and paste-safe in zsh/bash.
brew install \
  git git-lfs gh gnupg subversion \
  ripgrep fd sd ast-grep jq yq qsv duckdb csvkit visidata miller sqlite \
  bat fzf glow hyperfine tokei cloc git-delta just watchexec jc \
  coreutils findutils gnu-sed grep gawk make wget curl rsync restic tree less \
  p7zip zstd lz4 xz poppler exiftool \
  cmake ninja pkg-config shellcheck shfmt rclone \
  python@3.14 uv node pnpm

# Editor + notes (essentials). Browsers/security live in Part 3.
brew install --cask visual-studio-code obsidian
```

<br>

---

<br>

#### Step 3 of 11 - [Essential] M2 - Python tools via uv, Graphify, agent venv

Installs isolated Python tools and an agent Python environment for parsing, reporting, testing, and repo mapping.

<br>

```bash
uv tool update-shell 2>/dev/null || true
export PATH="$(uv tool dir --bin):$PATH"
uv tool install graphifyy        # package 'graphifyy'; command 'graphify'
graphify install                 # registers the /graphify skill with your AI assistant
uv tool install sqlite-utils
uv tool install httpie
uv tool install ruff
uv tool install pre-commit
uv tool install yamllint
uv tool install sqlfluff
uv tool install codespell

# Parsing/reporting libs go in a dedicated venv, not externally-managed system Python.
mkdir -p "$HOME/.local/bin"
uv venv "$HOME/.venvs/agent-tools" --python python3.14
uv pip install --python "$HOME/.venvs/agent-tools/bin/python" pandas openpyxl requests beautifulsoup4 lxml html5lib rich pytest pytest-cov python-dotenv markdownify
ln -sf "$HOME/.venvs/agent-tools/bin/python" "$HOME/.local/bin/agent-python"
grep -q '.local/bin' ~/.zprofile 2>/dev/null || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zprofile
export PATH="$HOME/.local/bin:$PATH"
# Use 'agent-python' when you need those parsing/reporting libraries.
```

<br>

---

<br>

#### Step 4 of 11 - [Recommended] M3 - configure rclone

Sets up cloud transfer for outputs and artifacts. Skip it on machines that never need direct cloud upload or sync.

<br>

```bash
rclone config            # create a remote, e.g. 'gdrive'
rclone listremotes
# rclone copy "$HOME/project/out" gdrive:project/out -P
```

<br>

---

<br>

#### Step 5 of 11 - [Essential] M4 - verify the essentials (new terminal first)

Confirms the installed tools are reachable from a fresh shell. This catches PATH issues before an agent starts work.

<br>

```bash
for t in brew code git svn gh rg fd sd sg jq yq duckdb qsv mlr csvstat bat fzf glow just jc watchexec python3 agent-python uv graphify node npm npx pnpm cmake ninja rclone rsync curl wget sqlite3; do
  if command -v "$t" >/dev/null 2>&1; then echo "OK   $t -> $(command -v "$t")"; else echo "MISS $t"; fi
done
node --version; uv --version
graphify --help | head -3
```

<br>

---

<br>

### Part 2 - .NET development

Modern cross-platform .NET only.

---

<br>

#### Step 6 of 11 - [Required for .NET] M5 - .NET SDK + global tools

Installs modern cross-platform .NET and common .NET helper tools. Skip it if this Mac will not work on .NET projects.

<br>

```bash
brew install --cask dotnet-sdk

# 'dotnet format' ships inside the SDK since .NET 6; no separate global tool is needed.
dotnet tool install --global dotnet-ef
dotnet tool install --global dotnet-outdated-tool
dotnet tool install --global dotnet-reportgenerator-globaltool
dotnet tool install --global dotnet-script

grep -q '.dotnet/tools' ~/.zprofile 2>/dev/null || echo 'export PATH="$HOME/.dotnet/tools:$HOME/.local/bin:$PATH"' >> ~/.zprofile
export PATH="$HOME/.dotnet/tools:$HOME/.local/bin:$PATH"
dotnet --list-sdks
```

<br>

---

<br>

### Part 3 - web / front-end QA + safe scanners

Skip on machines that never touch websites.

---

<br>

#### Step 7 of 11 - [Required for web/QA/security] M6 - browser, scanners, Node QA tools

Installs browser tooling, safe scanners, Playwright, Lighthouse, and web linters. Skip it outside web, QA, or approved security work.

<br>

```bash
brew install --cask google-chrome
brew install nuclei trivy nmap
nuclei -update-templates || true

# pnpm already came from brew in M1.
npm install -g typescript ts-node eslint prettier htmlhint stylelint markdownlint-cli2 serve http-server npm-check-updates lighthouse @lhci/cli playwright @playwright/test
npx playwright install
# Only scan systems you own or are explicitly authorized to test.
```

<br>

---

<br>

### Part 4 - optional extras and maintenance

Pick individually.

---

<br>

#### Step 8 of 11 - [Optional runtimes] M7 - JDK, Go, Rust, PowerShell

Adds extra runtimes only when projects require them. Keeping them optional keeps the base macOS setup lean.

This is the one macOS block that uses `sudo`. Run `sudo -v` on its own first and type your password, otherwise the password prompt swallows the rest of the pasted text.

<br>

```bash
# Install only when a project needs these runtimes.
brew install openjdk@21 go rustup-init powershell

# Make Homebrew OpenJDK easy for tools to discover.
if [ -d "$(brew --prefix openjdk@21)/libexec/openjdk.jdk" ]; then
  sudo ln -sfn "$(brew --prefix openjdk@21)/libexec/openjdk.jdk" /Library/Java/JavaVirtualMachines/openjdk-21.jdk
  grep -q 'openjdk@21' ~/.zprofile 2>/dev/null || echo 'export PATH="$(brew --prefix openjdk@21)/bin:$PATH"' >> ~/.zprofile
fi

rustup-init -y || true
grep -q '.cargo/bin' ~/.zprofile 2>/dev/null || echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.zprofile
export PATH="$HOME/.cargo/bin:$PATH"
```

<br>

---

<br>

#### Step 9 of 11 - [Optional media/docs] M8 - docs, image, OCR, and media tools

Adds heavier conversion and OCR tools for document, image, and media-heavy work. Skip it on machines with limited disk space.

<br>

```bash
brew install imagemagick ghostscript tesseract ffmpeg pandoc
```

<br>

---

<br>

#### Step 10 of 11 - [Optional shell comfort] M9 - zsh completions and highlighting

Adds shell completion and highlighting helpers. It improves interactive use but agents do not require it.

<br>

```bash
brew install zsh-autosuggestions zsh-syntax-highlighting zsh-completions
```

<br>

---

<br>

#### Step 11 of 11 - [Maintenance] M10 - update everything later

Updates Homebrew packages, casks, CLI tools, scanners, runtimes, and .NET tools. Run it later to keep a Mac current.

<br>

```bash
brew update; brew upgrade; brew upgrade --cask --greedy
command -v uv >/dev/null 2>&1 && uv tool upgrade --all
command -v nuclei >/dev/null 2>&1 && nuclei -update-templates || true
command -v trivy >/dev/null 2>&1 && trivy --download-db-only || true
command -v npm >/dev/null 2>&1 && npm update -g
command -v rustup >/dev/null 2>&1 && rustup update
if command -v dotnet >/dev/null 2>&1; then
  dotnet tool update --global dotnet-ef 2>/dev/null || true
  dotnet tool update --global dotnet-outdated-tool 2>/dev/null || true
  dotnet tool update --global dotnet-reportgenerator-globaltool 2>/dev/null || true
  dotnet tool update --global dotnet-script 2>/dev/null || true
fi
```

<br>

---

## Debian / Ubuntu (and WSL) setup

This Debian/Ubuntu setup has 8 numbered steps (Step 1 of 8 to Step 8 of 8), shown on every heading below. Run the essential steps first; add the rest only when the machine needs that capability.

**Run this before you paste anything.** Most blocks below start with `sudo`. If you paste a whole block while sudo is still asking for your password, sudo reads the rest of your pasted text as the password. The block then fails in ways that look random, and you end up editing and pasting one line at a time. Run this single line on its own, type your password, and then paste the blocks normally:

<br>

```bash
sudo -v
```

<br>

Sudo remembers you for about 15 minutes. If a later block asks for a password again, run `sudo -v` on its own once more before pasting that block.

| Block | Need | What it installs or checks |
| --- | --- | --- |
| L0 | Essential | Installs apt packages for build basics, search, data, docs/media, Python, and transfer tools. |
| L1 | Essential | Installs Linuxbrew and newer agent tools that apt may not provide well, including `hyperfine` and `shfmt`. |
| L2 | Essential | Installs uv tools, Graphify, and the agent Python environment. |
| L3 | Essential | Configures rclone and verifies the installed essentials. |
| L4 | Need for .NET | Installs the Microsoft package repo, .NET SDK, PowerShell, and .NET global tools. |
| L5 | Need for web/QA/security checks | Installs browser tooling, Nuclei, Trivy, Nmap, Playwright, Lighthouse, and linters. |
| L6 | Optional | Installs JDK only when a project needs Java. |
| L7 | Maintenance | Updates installed tools later. |

**Jump to a step**

| Step | Block | What it does | Need |
| --- | --- | --- | --- |
| [Step 1](#step-1-of-8---essential-l0---apt-base-tools) | L0 | Apt base tools | Essential |
| [Step 2](#step-2-of-8---essential-l1---linuxbrew-for-newer-agent-tools) | L1 | Linuxbrew for newer agent tools | Essential |
| [Step 3](#step-3-of-8---essential-l2---python-tools-via-uv-graphify-agent-venv) | L2 | Python tools via uv, Graphify, agent venv | Essential |
| [Step 4](#step-4-of-8---essential-l3---configure-rclone-and-verify-essentials) | L3 | Configure rclone and verify essentials | Essential |
| [Step 5](#step-5-of-8---required-for-net-l4---microsoft-repo-net-sdk-powershell-and-global-tools) | L4 | Microsoft repo, .NET SDK, PowerShell, global tools | Required for .NET |
| [Step 6](#step-6-of-8---required-for-webqasecurity-l5---browser-scanners-node-qa-tools) | L5 | Browser, scanners, Node QA tools | Required for web/QA/security |
| [Step 7](#step-7-of-8---optional-java-l6---jdk) | L6 | JDK | Optional Java |
| [Step 8](#step-8-of-8---maintenance-l7---update-everything-later) | L7 | Update everything later | Maintenance |

---

<br>

### Part 1 - core tools and runtimes

---

<br>

#### Step 1 of 8 - [Essential] L0 - apt base tools

Installs the Debian/Ubuntu base tools for builds, search, data, docs/media, Python, and transfer. `hyperfine` and `shfmt` are installed later through Linuxbrew because some Ubuntu/WSL apt repos do not provide them.

<br>

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential ca-certificates curl wget gnupg lsb-release software-properties-common apt-transport-https \
  git git-lfs subversion rsync restic unzip p7zip-full tar gzip xz-utils zstd lz4 tree less \
  ripgrep fd-find fzf bat jq sqlite3 libsqlite3-dev miller csvkit visidata \
  poppler-utils imagemagick ghostscript tesseract-ocr ffmpeg libimage-exiftool-perl pandoc \
  cmake ninja-build pkg-config shellcheck rclone \
  python3 python3-pip python3-venv python3-dev pipx

# Debian names two binaries differently; agents expect fd and bat.
mkdir -p "$HOME/.local/bin"
ln -sf "$(command -v fdfind)" "$HOME/.local/bin/fd" 2>/dev/null || true
ln -sf "$(command -v batcat)" "$HOME/.local/bin/bat" 2>/dev/null || true
grep -q '.local/bin' ~/.profile 2>/dev/null || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.profile
export PATH="$HOME/.local/bin:$PATH"
```

<br>

---

<br>

#### Step 2 of 8 - [Essential] L1 - Linuxbrew for newer agent tools

Adds Linuxbrew and newer CLI tools that apt may not provide well or may ship too old. This keeps agent tooling consistent across Linux machines and avoids apt package gaps for `hyperfine` and `shfmt`.

<br>

```bash
if ! command -v brew >/dev/null 2>&1; then
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
fi
if [ -x /home/linuxbrew/.linuxbrew/bin/brew ]; then
  eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
  grep -q 'linuxbrew/.linuxbrew/bin/brew shellenv' ~/.profile 2>/dev/null || echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.profile
fi
brew update
brew install \
  gh yq sd ast-grep duckdb glow hyperfine shfmt tokei git-delta just watchexec jc \
  uv node pnpm qsv go rustup-init

rustup-init -y || true
grep -q '.cargo/bin' ~/.profile 2>/dev/null || echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.profile
export PATH="$HOME/.cargo/bin:$PATH"
# (apt already provided rg/fd/fzf/jq/sqlite/miller/csvkit/visidata/rsync/pandoc/etc.)
```

<br>

---

<br>

#### Step 3 of 8 - [Essential] L2 - Python tools via uv, Graphify, agent venv

Installs isolated Python tools and an agent Python environment for parsing, reporting, testing, and repo mapping.

<br>

```bash
uv tool update-shell 2>/dev/null || true
export PATH="$(uv tool dir --bin):$PATH"
uv tool install graphifyy        # package 'graphifyy'; command 'graphify'
graphify install
uv tool install sqlite-utils
uv tool install httpie
uv tool install ruff
uv tool install pre-commit
uv tool install yamllint
uv tool install sqlfluff
uv tool install codespell

uv venv "$HOME/.venvs/agent-tools" --python python3
uv pip install --python "$HOME/.venvs/agent-tools/bin/python" pandas openpyxl requests beautifulsoup4 lxml html5lib rich pytest pytest-cov python-dotenv markdownify
ln -sf "$HOME/.venvs/agent-tools/bin/python" "$HOME/.local/bin/agent-python"
# Use 'agent-python' when you need those parsing/reporting libraries.
```

<br>

---

<br>

#### Step 4 of 8 - [Essential] L3 - configure rclone and verify essentials

Sets up transfer and confirms the installed tools are reachable. The verification step catches PATH or package issues early.

<br>

```bash
rclone config            # create a remote, e.g. 'gdrive'  (headless: pick "n" and follow rclone authorize)
rclone listremotes

for t in brew git svn gh rg fd sd sg jq yq duckdb qsv mlr bat fzf glow just jc watchexec python3 agent-python uv graphify go rustup rustc cargo node npm npx pnpm cmake ninja rclone rsync curl wget sqlite3; do
  if command -v "$t" >/dev/null 2>&1; then echo "OK   $t -> $(command -v "$t")"; else echo "MISS $t"; fi
done
graphify --help | head -3
```

<br>

---

<br>

### Part 2 - .NET development

Modern cross-platform .NET only.

---

<br>

#### Step 5 of 8 - [Required for .NET] L4 - Microsoft repo, .NET SDK, PowerShell, and global tools

Adds Microsoft's package repo, modern .NET, PowerShell, and .NET helper tools. Skip it if this Linux machine will not work on .NET projects.

<br>

```bash
. /etc/os-release
wget -q "https://packages.microsoft.com/config/${ID}/${VERSION_ID}/packages-microsoft-prod.deb" -O /tmp/ms-prod.deb
sudo dpkg -i /tmp/ms-prod.deb
rm /tmp/ms-prod.deb
sudo apt-get update
sudo apt-get install -y dotnet-sdk-10.0 powershell
# Need .NET 8 too? sudo apt-get install -y dotnet-sdk-8.0

# 'dotnet format' ships inside the SDK since .NET 6; no separate global tool is needed.
dotnet tool install --global dotnet-ef
dotnet tool install --global dotnet-outdated-tool
dotnet tool install --global dotnet-reportgenerator-globaltool
dotnet tool install --global dotnet-script
grep -q '.dotnet/tools' ~/.profile 2>/dev/null || echo 'export PATH="$HOME/.dotnet/tools:$HOME/.local/bin:$PATH"' >> ~/.profile
export PATH="$HOME/.dotnet/tools:$HOME/.local/bin:$PATH"
dotnet --list-sdks
pwsh --version
```

<br>

---

<br>

### Part 3 - web / front-end QA + safe scanners

Skip on machines that never touch websites.

---

<br>

#### Step 6 of 8 - [Required for web/QA/security] L5 - browser, scanners, Node QA tools

Installs browser tooling, safe scanners, Playwright, Lighthouse, and web linters. Skip it outside web, QA, or approved security work.

<br>

```bash
# Chrome for Lighthouse/manual checks on x86_64; on ARM, Playwright's bundled Chromium is enough.
if [ "$(uname -m)" = "x86_64" ]; then
  wget -q https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb -O /tmp/google-chrome.deb
  sudo apt-get install -y /tmp/google-chrome.deb || true
  rm -f /tmp/google-chrome.deb
fi

# Scanners via brew (kept current), plus nmap from apt.
brew install nuclei trivy
sudo apt-get install -y nmap
nuclei -update-templates || true

# pnpm already came from brew in L1.
npm install -g typescript ts-node eslint prettier htmlhint stylelint markdownlint-cli2 serve http-server npm-check-updates lighthouse @lhci/cli playwright @playwright/test
npx playwright install --with-deps
# Only scan systems you own or are explicitly authorized to test.
```

<br>

---

<br>

### Part 4 - optional extras and maintenance

Pick individually.

---

<br>

#### Step 7 of 8 - [Optional Java] L6 - JDK

Installs Java only when a project needs it. Keeping it optional avoids adding a runtime most repositories do not use.

<br>

```bash
# Install only when a project needs Java. Prefer JDK 21, fall back to JDK 17 on older releases.
sudo apt-get install -y openjdk-21-jdk || sudo apt-get install -y openjdk-17-jdk
java -version
```

<br>

---

<br>

#### Step 8 of 8 - [Maintenance] L7 - update everything later

Updates apt packages, brew tools, CLI tools, scanners, runtimes, and .NET tools. Run it later to keep a Linux setup current.

<br>

```bash
sudo apt-get update && sudo apt-get upgrade -y
command -v brew >/dev/null 2>&1 && brew update && brew upgrade
command -v uv >/dev/null 2>&1 && uv tool upgrade --all
command -v nuclei >/dev/null 2>&1 && nuclei -update-templates || true
command -v trivy >/dev/null 2>&1 && trivy --download-db-only || true
command -v npm >/dev/null 2>&1 && npm update -g
command -v rustup >/dev/null 2>&1 && rustup update
if command -v dotnet >/dev/null 2>&1; then
  dotnet tool update --global dotnet-ef 2>/dev/null || true
  dotnet tool update --global dotnet-outdated-tool 2>/dev/null || true
  dotnet tool update --global dotnet-reportgenerator-globaltool 2>/dev/null || true
  dotnet tool update --global dotnet-script 2>/dev/null || true
fi
```

<br>

---

## Shared (all platforms)

### rclone: why it is here and how to configure it

Why. rclone is the simplest way for an agent to read and write cloud storage. Instead of standing up an MCP server, an OAuth app, or a vendor SDK, one command moves files directly: rclone copy local remote:path uploads, rclone sync mirrors a folder, and there is no need to zip a large directory or click through a browser each time. It speaks Google Drive, S3, OneDrive, Dropbox, SFTP, and more behind one uniform interface, which keeps agent prompts short and deterministic.

#### One-time setup: rclone config (Google Drive example)

<br>

```bash
rclone config
#  n                      -> New remote
#  name>  gdrive          -> any short name; you reference it as gdrive:
#  Storage> drive         -> Google Drive (type the name or its number)
#  client_id>             -> leave blank (Enter)
#  client_secret>         -> leave blank
#  scope> 1               -> full access
#  root_folder_id>        -> blank
#  service_account_file>  -> blank
#  Edit advanced config?  -> n
#  Use web browser to authenticate?  -> y   (opens a browser; sign in and allow)
#       headless/SSH box? -> n, then run the printed 'rclone authorize' on a desktop and paste the token
#  Configure as a Shared Drive (Team Drive)? -> n
#  Keep this remote?      -> y
#  q                      -> quit
```

<br>

#### Daily use

<br>

```bash
rclone listremotes                                   # confirm 'gdrive:' exists
rclone copy "PATH/TO/out" gdrive:project/out -P      # upload, with progress
rclone sync "PATH/TO/out" gdrive:project/out --dry-run   # preview a mirror (no changes)
rclone sync "PATH/TO/out" gdrive:project/out         # mirror for real (removes extras on remote)
rclone lsf gdrive:project/out                        # list what is there
```

<br>

Use copy when you only add files; use sync (after a --dry-run) when the remote should exactly match local. The gdrive: remote name is identical on every OS.

### Agent MCP servers

Two Model Context Protocol servers that give an agent structured access to task tracking and to Subversion. Both install globally through npm, so the same two lines work on Windows, macOS, and Linux once Node LTS from Part 1 is present.

<br>

```bash
npm install -g vikunja-fastmcp
npm install -g svn-agent-mcp
```

<br>

- `vikunja-fastmcp` provides the `vikunja-mcp` command. It gives an agent typed access to Vikunja projects, tasks, labels, comments, and relations, so tracked work stays in the tracker instead of in chat scrollback.
- `svn-agent-mcp` provides the `svn-agent-mcp` command. It wraps Subversion in agent-safe operations such as status, diff, log, blame, and guarded writes, so an agent inspects and commits through a checked interface rather than raw `svn` commands.

Confirm both resolved on `PATH`:

<br>

```bash
vikunja-mcp --version
svn-agent-mcp --version
```

<br>

Then register each server with your assistant using that assistant's own MCP configuration.

---

### Prompt: update AGENTS.md with available tools

Use this prompt inside any repository after installing only the parts that the machine needs. It tells the agent to inspect what is actually installed, then update `AGENTS.md` without claiming unavailable tools exist.

<br>

```text
Update this repository's AGENTS.md with the local toolchain that is actually installed on this machine.

Rules:
- First inspect the existing AGENTS.md, CLAUDE.md, GEMINI.md, or other agent rule files.
- Preserve stricter local project rules and do not remove project-specific instructions.
- Detect the OS and check tool availability with real commands before writing claims.
- Add only tools that are installed and reachable on PATH, or clearly mark a tool group as optional/not installed.
- Cover both Git and Subversion, because Part 1 installs both. Say which one this repository actually uses.
- Keep the edit project-neutral, ASCII-only, and compact.
- After editing, show the diff and summarize what changed.
- Do not commit unless I ask.

Suggested AGENTS.md section shape:

## Local Toolchain and Usage Rules

This machine may have part or all of the agent toolchain installed. Prefer fast local tools when they are available, and check before relying on optional groups.

Capability checks to run first:
- Search: `rg --version`; `fd --version`; `sg --version`
- Data: `jq --version`; `yq --version`; `duckdb --version`; `qsv --version`; `csvstat --version`; `vd --version`
- Python tools: `uv --version`; `graphify --help`; `agent-python --version` on macOS/Linux; `py --version` on Windows
- Web/QA: `node --version`; `npm --version`; `npx playwright --version`; `lighthouse --version`
- .NET: `dotnet --list-sdks`; on Windows locate MSBuild with `vswhere` if needed
- Transfer: `rclone version`; `rsync --version` on macOS/Linux or inside WSL
- Version control: `git --version`; `svn --version --quiet`
- Security tools: `nuclei -version`; `trivy --version`; `nmap --version` only for authorized targets

Write the AGENTS.md section from observed tools, using wording like:
- Search: use `rg`, `fd`, and `sg` when available before manual file inspection.
- Data: use `jq`, `yq`, `duckdb`, `qsv`, `csvkit`, `visidata`, or `sqlite-utils` when available for structured files.
- Docs/media: use `bat`, `glow`, `pandoc`, `poppler`, `exiftool`, `imagemagick`, `tesseract`, and `ffmpeg` only if installed.
- Build: use installed project runtimes such as `dotnet`, MSBuild, `cmake`, `ninja`, `node`, `pnpm`, `python`, `uv`, `go`, `rust`, or Java only when present and relevant.
- Transfer: use `rclone` or `rsync` when configured.
- Security: use `nuclei`, `trivy`, and `nmap` only on systems the owner controls or explicitly asks to test.
- Repo graph: use `graphify .` on large code/spec/doc trees if `graphify` is installed. In PowerShell call `graphify .`, not `/graphify .`.

Windows PowerShell note: `curl` may be an alias for Invoke-WebRequest; use `curl.exe` for HTTP checks.
Do not assume Ollama or any local model runtime is installed; this toolchain is for operating tools only.
If a tool is missing, report it and fall back to the nearest installed tool; do not silently do slow manual work.
```

<br>

### Prompt: update this machine later

Use this prompt when you want an agent to update the installed tools and refresh `AGENTS.md` if the installed set changed.

<br>

```text
Update the installed toolchain on this machine, then refresh this repository's AGENTS.md with only the tools that are actually installed if anything changed.

1. Detect the OS and run the matching update commands:
   - Windows: winget upgrade --all --include-unknown; scoop update *; uv tool upgrade --all; go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest; nuclei -update-templates; trivy --download-db-only; npm update -g; rustup update; update each dotnet global tool; wsl --update
   - macOS: brew update && brew upgrade && brew upgrade --cask --greedy; uv tool upgrade --all; nuclei -update-templates; trivy --download-db-only; npm update -g; rustup update; update dotnet global tools
   - Debian/Ubuntu: sudo apt-get update && sudo apt-get upgrade -y; brew update && brew upgrade if present; uv tool upgrade --all; nuclei -update-templates; trivy --download-db-only; npm update -g; update dotnet global tools
2. Run `uv tool update-shell`, `uv tool dir --bin`, `graphify --help`, and `uv tool upgrade graphifyy` to keep Python CLI tools reachable. Use the OS package manager to update uv itself when uv was installed by WinGet/Homebrew.
3. Run the platform verify loop and report any MISS lines.
4. On Windows, verify `Get-Module -ListAvailable ImportExcel` still returns the module.
5. If tools were added or removed, edit AGENTS.md to match the observed machine. Preserve stricter local rules.
Do not commit unless I ask.
```

<br>

---

## Official package references

| Area | Reference |
| --- | --- |
| WinGet | [learn.microsoft.com/windows/package-manager/winget](https://learn.microsoft.com/windows/package-manager/winget/) |
| Scoop | [scoop.sh](https://scoop.sh/) |
| VS Build Tools component IDs | [workload-component-id-vs-build-tools](https://learn.microsoft.com/visualstudio/install/workload-component-id-vs-build-tools) (uses `Microsoft.Net.Component.*`) |
| .NET Framework dev packs | [guide-for-developers](https://learn.microsoft.com/dotnet/framework/install/guide-for-developers) (WinGet `Microsoft.DotNet.Framework.DeveloperPack_4`) |
| Windows Sandbox / Hyper-V | [Windows Sandbox](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/) (feature `Containers-DisposableClientVM`; Hyper-V `Microsoft-Hyper-V`) |
| WSL | [learn.microsoft.com/windows/wsl/install](https://learn.microsoft.com/windows/wsl/install) |
| Homebrew | [brew.sh](https://brew.sh/) |
| .NET (10) install | [learn.microsoft.com/dotnet/core/install](https://learn.microsoft.com/dotnet/core/install/) |
| uv (tools + PATH) | [docs.astral.sh/uv/concepts/tools](https://docs.astral.sh/uv/concepts/tools/) |
| Graphify | [github.com/safishamsi/graphify](https://github.com/safishamsi/graphify) (PyPI `graphifyy`, command `graphify`) |
| qsv | [github.com/dathere/qsv](https://github.com/dathere/qsv) (successor to the archived `xsv`) |
| Nuclei | [docs.projectdiscovery.io/opensource/nuclei/install](https://docs.projectdiscovery.io/opensource/nuclei/install) |
| rclone | [rclone.org/docs](https://rclone.org/docs/) |
| Microsoft Coreutils | [github.com/microsoft/coreutils](https://github.com/microsoft/coreutils) (WinGet `Microsoft.Coreutils`) |
| SlikSVN | [sliksvn.com/download](https://sliksvn.com/download/) (standalone Windows command-line SVN client) |
| TortoiseSVN | [tortoisesvn.net](https://tortoisesvn.net/) (Windows SVN shell extension) |
| Trivy | [trivy.dev/docs/latest/getting-started/installation](https://trivy.dev/docs/latest/getting-started/installation/) |
| Rustup | [rustup.rs](https://rustup.rs/) (cross-platform Rust toolchain installer) |
| Node.js releases | [nodejs.org/en/download](https://nodejs.org/en/download) (WinGet `OpenJS.NodeJS.LTS`; npm ships inside Node) |
| Git for Windows silent install | [gitforwindows.org/silent-or-unattended-installation](https://gitforwindows.org/silent-or-unattended-installation) (`/COMPONENTS`; omit `ext` to skip the Explorer menu) |
| NuGet CLI | [learn.microsoft.com/nuget/reference/nuget-exe-cli-reference](https://learn.microsoft.com/nuget/reference/nuget-exe-cli-reference) (WinGet `Microsoft.NuGet`; the .NET SDK already includes NuGet) |
| Vikunja FastMCP | [npmjs.com/package/vikunja-fastmcp](https://www.npmjs.com/package/vikunja-fastmcp) (command `vikunja-mcp`) |
| SVN Agent MCP | [npmjs.com/package/svn-agent-mcp](https://www.npmjs.com/package/svn-agent-mcp) (command `svn-agent-mcp`) |

---

## License

Released under the Zero-Clause BSD license (0BSD). Use, copy, modify, and distribute it freely. See [LICENSE](LICENSE) for the warranty disclaimer.
