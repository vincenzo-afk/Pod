The core idea is:

> **POD = Persistent, Open, Developer environment** — one local execution environment where users can run, manage, inspect, record, replay, and automate commands and long-running processes without opening separate terminal windows, while exposing a clean API/MCP interface for external AI agents.

And importantly:

- **No natural-language parser is part of the core.**
- POD executes explicit commands predictably.
- AI is **external** and connects through API/MCP.
- Multiple processes can run concurrently.
- Sessions persist independently of the UI.
- Command/output history is stored locally and is searchable/viewable.
- POD can implement/provide its own developer tooling instead of requiring every CLI separately.
- Shell compatibility is an adapter layer, not the fundamental architecture.

Below is the complete specification I'd use as the project's master plan.

---

# POD — Complete Project Specification

## 1. Product definition

### Name

# **POD**

Possible internal expansion:

**Persistent Open Developer Environment**

The expansion is optional; the name itself can simply be **POD**.

### One-line description

> **POD is a persistent, GUI-grade developer environment that unifies terminal execution, process management, command history, developer tooling, and external AI-agent control in one application.**

### Core problem

Modern development requires constantly switching between:

```text
Terminal 1 → frontend
Terminal 2 → backend
Terminal 3 → database
Terminal 4 → Git
Terminal 5 → Docker
Terminal 6 → logs
Terminal 7 → SSH
```

and separately installing/managing:

```text
Git
GitHub CLI
Node
Python
Rust
Docker CLI
kubectl
etc.
```

POD turns that into:

```text
                         POD
                          │
          ┌───────────────┼────────────────┐
          │               │                │
       Commands        Sessions          Tools
          │               │                │
          └───────────────┼────────────────┘
                          │
                    Persistent Runtime
                          │
             ┌────────────┼────────────┐
             ↓            ↓            ↓
          frontend      backend      database
             ↓            ↓            ↓
          running       running      running
```

---

# 2. Core principles

These should be architectural rules.

### Principle 1 — Deterministic first

POD does **not** need an LLM to understand commands.

This:

```text
git status
```

must execute deterministically.

This:

```text
npm run dev
```

must execute deterministically.

AI can connect externally, but the core runtime should not depend on AI.

---

### Principle 2 — UI is not the runtime

This is extremely important.

```text
POD UI
   │
   │ IPC/API
   ↓
POD Runtime
   │
   ├── Session A
   ├── Session B
   ├── Session C
   └── Session D
```

Closing the UI must **not automatically kill sessions**.

You should be able to:

```text
open POD
    ↓
start frontend
    ↓
detach
    ↓
close POD
    ↓
reopen POD
    ↓
attach to frontend
```

---

### Principle 3 — Everything is a session

Instead of thinking:

> terminal window

POD thinks:

> **execution session**

A session contains:

```text
Session
├── ID
├── project
├── working directory
├── environment
├── command
├── process tree
├── PTY
├── stdin
├── stdout
├── stderr
├── status
├── timestamps
├── history
├── metadata
└── recording
```

---

### Principle 4 — Local-first

Command history, output, sessions, recordings and metadata should be locally stored by default.

No cloud account should be required for the core product.

---

# 3. High-level architecture

```text
┌──────────────────────────────────────────────────────────┐
│                         POD UI                            │
│                                                          │
│  Terminal │ Sessions │ Git │ Logs │ Processes │ Tools   │
└────────────────────────────┬─────────────────────────────┘
                             │
                         IPC / API
                             │
┌────────────────────────────▼─────────────────────────────┐
│                     POD CORE RUNTIME                     │
│                                                          │
│  Command Engine                                          │
│  Session Manager                                         │
│  Process Manager                                         │
│  PTY Manager                                             │
│  History Engine                                          │
│  Recording Engine                                        │
│  Event Bus                                                │
│  Workspace Manager                                       │
│  Environment Manager                                     │
│  Permission Engine                                       │
│  Plugin Runtime                                           │
└───────────────┬───────────────────────┬──────────────────┘
                │                       │
        ┌───────▼────────┐       ┌──────▼──────────┐
        │ Native Tools   │       │ External Tools  │
        │                │       │                 │
        │ Git            │       │ Shells          │
        │ GitHub         │       │ Node            │
        │ HTTP           │       │ Python          │
        │ JSON/YAML      │       │ Rust            │
        │ Ports          │       │ Docker          │
        │ Processes      │       │ Kubernetes      │
        └────────────────┘       └─────────────────┘
                │
        ┌───────▼──────────────────────────────────────┐
        │              External Integration             │
        │                                               │
        │ REST API │ WebSocket │ MCP │ CLI │ SDK       │
        └───────────────────────────────────────────────┘
```

---

# 4. Command engine

This is the heart of POD.

It needs to understand explicit commands and convert them into a normalized internal representation.

For example:

```text
git status
```

could become:

```text
Command {
    executable: "git",
    args: ["status"],
    cwd: "...",
    env: {...}
}
```

Native POD commands can become:

```text
Command {
    type: "native",
    operation: "git.status"
}
```

---

# 5. Command compatibility

POD should eventually support several command styles.

### Native POD commands

```text
pod status
pod session list
pod session attach
pod process list
pod history
pod git status
```

### POSIX-style

```bash
ls
cd
cat
grep
find
rm
cp
mv
```

### Windows-style

```cmd
dir
copy
move
del
```

### PowerShell-style

```powershell
Get-ChildItem
Get-Process
Get-Content
```

### Developer commands

```text
git
npm
pnpm
python
cargo
docker
kubectl
```

But compatibility should be implemented progressively.

---

# 6. Internal Command IR

A unified intermediate representation is important.

Example:

```text
CommandRequest
│
├── command
├── arguments
├── cwd
├── environment
├── stdin
├── timeout
├── session_id
├── permissions
├── execution_profile
└── interactive
```

The execution layer then decides whether it is:

```text
native POD operation
        OR
external executable
        OR
shell command
        OR
plugin
```

This gives POD a common execution model.

---

# 7. Multiple simultaneous commands

This is one of POD's defining features.

Example:

```text
Session 1
npm run dev
● RUNNING

Session 2
python backend.py
● RUNNING

Session 3
docker compose up
● RUNNING

Session 4
npm test -- --watch
● RUNNING
```

All exist simultaneously.

The user does not need four terminal windows.

---

# 8. Detach / continue workflow

This directly addresses your original problem.

User:

```text
npm run dev
```

POD starts it.

Then:

### Hotkey

```text
Ctrl + Enter
```

or whatever keymap the user configures.

Meaning:

> **Detach current session and return to command input.**

Result:

```text
frontend ● RUNNING
```

Then user runs:

```text
python backend.py
```

Detach.

Then:

```text
docker compose up
```

Detach.

Now:

```text
POD
├── frontend   ●
├── backend    ●
└── database   ●
```

All continue running.

---

# 9. Attach / switch sessions

The user can:

```text
/attach frontend
```

or:

```text
/attach session-id
```

Then POD reconnects the terminal view to that process.

The process itself never needed to restart.

---

# 10. Persistent sessions

Sessions survive:

- terminal UI closing
- switching tabs
- switching panes
- application restart, where technically supported
- temporary UI disconnects

Session state:

```text
POD Runtime
│
├── session_001
│   └── frontend
│
├── session_002
│   └── backend
│
└── session_003
    └── database
```

---

# 11. GUI-grade terminal

This is a major POD feature.

It should **not feel like a traditional terminal window**.

The terminal should behave more like an editor/document.

## Editing

Support:

- click anywhere
- cursor positioning
- mouse selection
- line selection
- block selection
- multi-cursor
- copy/paste
- rich text clipboard where appropriate
- editable previous commands
- command rerun
- command modification
- keyboard navigation
- history navigation
- autocomplete

---

# 12. Command blocks

Every execution becomes a block.

Example:

```text
┌───────────────────────────────────────────────┐
│ $ npm run build                         14:32 │
│                                               │
│ > vite build                                  │
│ ✓ 184 modules transformed                     │
│ ✓ built in 1.42s                              │
│                                               │
│ Exit code: 0                                  │
│                                               │
│ [Collapse] [Copy] [Rerun] [Edit]              │
└───────────────────────────────────────────────┘
```

Each block is independently:

- collapsible
- copyable
- rerunnable
- editable
- searchable
- exportable
- recordable

---

# 13. Scrollback search

Search should support:

### Normal search

```text
error
```

### Regex

```regex
ERROR|WARN|Exception
```

### Fuzzy search

```text
conn refused
```

could find:

```text
connection refused
```

Search should cover:

- current terminal
- current session
- project history
- all stored sessions

---

# 14. Autocomplete

Autocomplete sources:

```text
command history
filesystem
environment variables
known commands
shell metadata
Git repositories
POD slash commands
plugins
project configuration
```

Example:

```text
git ch
```

suggests:

```text
git checkout
git cherry-pick
```

History:

```text
npm run d
```

suggests:

```text
npm run dev
```

---

# 15. Tabs

POD should support:

```text
[Frontend] [Backend] [Logs] [Git] [+]
```

Tabs can represent:

- terminal sessions
- tool views
- Git
- HTTP
- database
- logs
- process trees
- notebooks

---

# 16. Split panes

Example:

```text
┌──────────────────────┬──────────────────────┐
│ frontend             │ backend              │
│ npm run dev          │ python server.py     │
│                      │                      │
│ :3000                │ :8000                │
├──────────────────────┴──────────────────────┤
│ logs                                         │
│ 14:32 request received                      │
│ 14:32 response 200                          │
└─────────────────────────────────────────────┘
```

Support:

- horizontal split
- vertical split
- resize
- move pane
- drag tab
- close
- restore layout

---

# 17. Rich output rendering

POD should detect structured output.

### JSON

Instead of:

```text
{"name":"pod","version":"1.0"}
```

render:

```text
name      pod
version   1.0
```

with expandable objects.

### Tables

Render as actual tables.

### YAML

Structured YAML viewer.

### Markdown

Render Markdown.

### Images

Display supported terminal-generated images inline.

---

# 18. Clickable entities

Detect things such as:

```text
http://localhost:3000
https://github.com/...
src/components/App.tsx:42
commit abc123
port 3000
```

Clicking them can:

- open browser
- open file
- open Git commit
- open port inspector
- attach to service

---

# 19. Notebook mode

POD can have a Markdown/script mode.

Example:

````markdown
# Backend

Start API:

```bash
python server.py
````

Check:

```bash
curl localhost:8000
```

````

Blocks can be executed individually.

This turns POD into a lightweight developer notebook.

---

# 20. Slash command system

Slash commands are **POD commands**, not shell commands.

### Core

```text
/help
/run
/new
/attach
/detach
/kill
````

### History

```text
/history
/search
```

### UI

```text
/theme
/keymap
```

### Session management

```text
/share
/record
/replay
/save
/export
```

### Configuration

```text
/plugin
/config
/doctor
/api
```

---

# 21. `/help`

It should be self-discoverable.

```text
/help
```

returns:

```text
POD Commands

/new       Create session
/attach    Attach session
/detach    Detach session
/kill      Kill session
/history   Command history
/search    Search history/output
/record    Record session
/replay    Replay session
/export    Export session
/plugin    Manage plugins
/config    Configuration
/doctor    Diagnose POD
/api       API information
```

Every command should support:

```text
/help attach
```

with detailed documentation.

---

# 22. Tab completion

Typing:

```text
/
```

shows:

```text
/help
/history
/search
/new
/attach
/detach
...
```

Typing:

```text
/att
```

suggests:

```text
/attach
```

Arguments should also autocomplete.

---

# 23. Local history system

Yes — **absolutely store command history and output locally.**

This should be a first-class subsystem.

For every command:

```text
HistoryEntry
├── ID
├── timestamp
├── session ID
├── project ID
├── working directory
├── command
├── arguments
├── environment metadata
├── stdout
├── stderr
├── exit code
├── duration
├── process ID
├── tags
└── recording reference
```

---

# 24. Example history

```text
Today

14:32  npm run dev
       exit: running

14:28  git status
       exit: 0

14:20  cargo test
       exit: 1

13:54  docker compose up
       exit: running
```

Click one:

```text
Command:
cargo test

Working directory:
/projects/pod

Started:
13:54:21

Duration:
4.81s

Exit code:
1

Output:
...

[Copy]
[Rerun]
[Edit]
[Export]
```

---

# 25. Store all output locally

You specifically asked for this.

POD can locally store:

- commands
- stdout
- stderr
- exit codes
- timestamps
- process state
- session metadata
- terminal dimensions
- recording events
- AI actions
- API activity
- plugin actions

This creates a **local execution history**.

---

# 26. Local database

A good initial choice is:

**SQLite**

Conceptually:

```text
POD database
│
├── projects
├── sessions
├── commands
├── outputs
├── processes
├── recordings
├── events
├── api_tokens
├── plugins
├── settings
└── audit_logs
```

Large output should not necessarily be shoved into a single database row forever.

Use:

```text
SQLite
+
content/blob storage
```

for large recordings/output.

---

# 27. History privacy

Because this is local history, there is a serious security issue.

Commands can contain:

```text
API_KEY=...
password=...
Authorization: Bearer ...
ssh credentials
database URLs
```

Therefore POD needs **secret redaction**.

Example:

```text
npm publish --token=SECRET
```

stored as:

```text
npm publish --token=[REDACTED]
```

while allowing the actual process to receive the real value.

Users should be able to configure:

```text
never store
redact
store encrypted
store everything
```

---

# 28. History UI

Create a dedicated:

# History

with:

```text
Search
[________________________]

Filters:
Project
Session
Date
Exit code
Command
Tags
```

Results:

```text
✓ git status
✗ npm test
✓ cargo build
● npm run dev
```

Clicking an entry restores the entire command/output block.

---

# 29. `/replay`

Example:

```text
/replay session_42
```

POD reconstructs the recorded interaction.

For safety, replay should have modes:

```text
Preview
Step-by-step
Confirm each command
Automatic
```

---

# 30. `/record`

```text
/record start
```

records:

- commands
- input
- output
- timing
- session events
- process events
- terminal resizing

Then:

```text
/record stop
```

creates a replayable session.

---

# 31. Recordings as scripts

A recording can eventually become:

```text
pod-script.yaml
```

containing:

```yaml
steps:
  - command: git status
  - command: npm install
  - command: npm run build
  - command: npm test
```

This lets users turn interactive work into reproducible workflows.

---

# 32. External AI integration

This is **not an AI terminal**.

Instead:

```text
                 AI AGENT
                    │
             MCP / API / SDK
                    │
                    ↓
                  POD
                    │
             Session Manager
                    │
                    ↓
               Processes
```

Examples:

- Claude Code
- Codex
- Goose
- Aider
- custom agents
- internal automation systems

can connect to POD.

---

# 33. MCP server

POD should expose an MCP server.

Potential tools:

```text
pod_spawn
pod_read
pod_write
pod_resize
pod_signal
pod_kill
pod_list_sessions
pod_attach
pod_detach
pod_get_history
pod_get_output
pod_run
```

---

# 34. Agent API

External agent:

```text
POST /sessions
```

creates a session.

Then:

```text
POST /sessions/:id/input
```

writes input.

```text
GET /sessions/:id/output
```

reads output.

```text
POST /sessions/:id/signal
```

sends signals.

```text
DELETE /sessions/:id
```

kills it.

---

# 35. Streaming

Agents shouldn't need to poll constantly.

Use:

```text
WebSocket
```

or another streaming transport.

Events:

```json
{
  "type": "stdout",
  "session": "abc123",
  "data": "Server started on port 3000"
}
```

Other events:

```text
session.created
session.started
stdout
stderr
process.started
process.exited
session.detached
session.attached
session.failed
```

---

# 36. Structured JSON mode

Normal human output:

```text
Server started on port 3000
```

Agent mode:

```json
{
  "event": "process.started",
  "session_id": "abc123",
  "pid": 4218,
  "port": 3000,
  "status": "running"
}
```

This is extremely useful for AI agents.

---

# 37. Project-scoped sessions

An agent should attach to:

```text
/project/pod
```

and only see/control sessions belonging to that project.

Example:

```text
POD
│
├── Project: POD
│   ├── frontend
│   ├── backend
│   └── tests
│
├── Project: AgentWeb
│   ├── dev
│   └── crawler
│
└── Project: another-project
```

This prevents accidental cross-project operations.

---

# 38. AI permission modes

You specifically requested:

### Ask

Agent asks before dangerous operations.

```text
AI wants to execute:

rm -rf build/

[Allow] [Deny]
```

### Auto-safe

Automatically allow low-risk operations:

```text
git status
ls
npm test
```

but require approval for destructive actions.

### Sandboxed

Agent runs inside restricted environment.

---

# 39. AI audit log

Every AI action should be recorded:

```text
14:32:01
Agent: Codex

Action:
spawn

Command:
npm test

Session:
pod-project-42

Permission:
auto-safe

Result:
exit 0
```

This becomes searchable.

---

# 40. AI session replay

An AI session can be reconstructed:

```text
Agent
 ↓
spawn
 ↓
stdout
 ↓
write
 ↓
run tests
 ↓
stderr
 ↓
retry
 ↓
success
```

Useful for debugging agent behavior.

---

# 41. Authentication

External clients need authentication.

For example:

```text
pod api token create
```

creates a token.

Tokens should support:

- scopes
- expiration
- revocation
- project restrictions
- read-only access
- execution access

---

# 42. CLI

Even though POD has a GUI, it should provide a small bootstrap CLI.

Examples:

```bash
pod
pod attach
pod session list
pod api token
pod api serve
```

And:

```bash
pod attach --agent
```

for external automation.

---

# 43. Developer tools

POD should eventually become more than a terminal.

## Git panel

Display:

```text
Branches
Commits
Working tree
Staged files
Unstaged files
Diff
Remotes
```

Actions:

```text
stage
unstage
commit
checkout
branch
merge
rebase
stash
```

---

# 44. Diff viewer

Instead of:

```text
git diff
```

only producing text, POD can render:

```text
App.tsx

- const old = ...
+ const updated = ...
```

with:

- syntax highlighting
- side-by-side view
- inline view
- file navigation

---

# 45. Commit graph

Visual Git graph:

```text
●──●──●──● main
     \
      ●──● feature
```

Click commits for:

- metadata
- changed files
- diff
- parent
- branches

---

# 46. GitHub functionality

Instead of requiring `gh` for supported operations, POD can have its own GitHub integration.

Examples:

```text
repo list
repo clone
issue list
issue create
pr list
pr create
pr checkout
workflow list
workflow run
```

These can use GitHub's APIs directly.

This is how POD achieves your goal of **not requiring separate CLI installation for supported functionality**.

---

# 47. HTTP client

Built-in HTTP tool:

```text
GET https://api.example.com/users
```

with:

- headers
- query parameters
- body
- authentication
- request history
- response viewer

---

# 48. JSON/YAML viewer

Support:

- tree view
- raw view
- search
- copy
- formatting
- validation
- path navigation

Example:

```text
response
├── users
│   ├── 0
│   │   ├── id
│   │   └── name
│   └── 1
└── metadata
```

---

# 49. Log tailer

Example:

```text
Logs
────────────────────────────

14:32:10 INFO request /api/users
14:32:11 INFO response 200
14:32:12 WARN cache miss
14:32:13 ERROR database timeout
```

Features:

- follow
- pause
- filter
- regex
- search
- highlighting
- structured log parsing

---

# 50. Port inspector

Show:

```text
Port    Process       PID
3000    node          4218
8000    python        8123
5432    postgres      9211
6379    redis         9302
```

Click:

```text
localhost:3000
```

opens the application.

---

# 51. Process tree

```text
POD
└── npm
    └── node
        ├── vite
        └── esbuild
```

Actions:

```text
inspect
signal
kill
restart
attach
```

---

# 52. Container dashboard

Eventually:

```text
Docker
│
├── frontend     running
├── backend      running
├── postgres     running
└── redis        running
```

Show:

- CPU
- memory
- ports
- logs
- mounts
- environment
- status

---

# 53. Kubernetes dashboard

Later:

```text
Cluster
├── namespaces
├── deployments
├── pods
├── services
├── logs
└── events
```

This should be an optional subsystem/plugin because Kubernetes is a substantial domain.

---

# 54. Environment/secrets manager

Project environment:

```text
DATABASE_URL
API_URL
NODE_ENV
PORT
```

Secrets should be stored securely rather than plain text where possible.

Features:

- project-scoped variables
- global variables
- environment profiles
- secret masking
- import/export
- `.env` support
- secure storage

---

# 55. Task runner

POD can discover:

```text
package.json
Makefile
Cargo.toml
pyproject.toml
Taskfile
```

and expose:

```text
Tasks

dev
build
test
lint
format
deploy
```

The task runner doesn't need to replace every build system.

It acts as a unified interface.

---

# 56. Database client

POD can provide database panes for supported databases.

Potentially:

```text
PostgreSQL
SQLite
MySQL
Redis
```

with:

- connection manager
- SQL editor
- schema explorer
- query results
- query history
- export

---

# 57. REPL panes

A REPL can live inside a pane:

```text
Python
Node
Rust
SQL
```

Example:

```text
┌─────────────────────────────┐
│ Python REPL                 │
│                             │
│ >>> import requests         │
│ >>> requests.get(...)       │
│ <Response [200]>            │
└─────────────────────────────┘
```

---

# 58. Plugin system

POD should be extensible.

Your requested model:

# WASM plugins

A plugin can add:

```text
commands
panels
renderers
integrations
slash commands
API endpoints
```

Example:

```text
pod plugin install postgres
```

adds:

```text
Database panel
PostgreSQL tools
SQL renderer
```

---

# 59. Plugin security

Plugins should not automatically get unrestricted machine access.

Capabilities should be explicit:

```text
filesystem.read
filesystem.write
network
process.spawn
database
secrets
ui
```

User can approve capabilities.

---

# 60. Themes

Support:

```text
dark
light
OLED
custom
```

Theme configuration should cover:

- terminal
- UI
- syntax highlighting
- status indicators
- panels
- diff viewer

---

# 61. Keymaps

Users can customize every shortcut.

Example:

```text
detach_session = Ctrl+Enter
command_palette = Ctrl+Space
new_session = Ctrl+N
search = Ctrl+F
history = Ctrl+H
```

Keymap profiles:

```text
Default
Vim
Emacs
Custom
```

---

# 62. Configuration

Central config:

```text
POD config
├── appearance
├── terminal
├── keymap
├── history
├── security
├── plugins
├── runtimes
├── API
└── remote
```

Potential format:

```text
pod.toml
```

or another human-readable configuration format.

---

# 63. Configuration sync

Optional synchronization across machines:

```text
Machine A
    ↓
POD configuration
    ↓
Sync
    ↓
Machine B
```

Only configuration should sync by default.

**Do not automatically sync command history or secrets.**

---

# 64. Remote sessions

POD should eventually support:

```text
Local POD
    │
    └── SSH ──→ Remote machine
```

or:

```text
POD client
    │
 WebSocket
    │
    ↓
POD runtime
```

The local UI becomes a client to a remote runtime.

---

# 65. SSH

A remote session:

```text
POD
 ↓
SSH
 ↓
Linux server
 ↓
session
```

should still provide:

- attach
- detach
- logs
- recording
- resizing
- input
- output

where supported.

---

# 66. Remote WebSocket runtime

For POD-to-POD:

```text
POD Desktop
     │
 WebSocket
     │
     ↓
POD Runtime
     │
     ├── sessions
     ├── processes
     └── tools
```

Authentication and encryption are mandatory.

---

# 67. Sandboxed execution

POD needs execution profiles.

### Normal

Full user permissions.

### Restricted

Limited filesystem/network access.

### Project sandbox

Only:

```text
/project
```

is writable.

### Agent sandbox

Designed specifically for external AI agents.

This is especially important because an external agent can execute commands.

---

# 68. Permission model

Potential operations:

```text
filesystem
process
network
secrets
system
containers
remote
```

Permissions can be:

```text
allow
deny
ask
```

Example:

```text
Agent requests:

DELETE /project/node_modules

Permission:
filesystem.delete

[Allow Once]
[Allow Project]
[Deny]
```

---

# 69. Doctor command

```text
/doctor
```

checks:

```text
✓ Runtime
✓ Database
✓ PTY
✓ Permissions
✓ Shell integration
✓ Git
✓ Node
✓ Python
✓ Network
✓ Plugins
✓ API
```

and explains failures.

---

# 70. Recording architecture

Every session can optionally emit an event stream:

```text
timestamp
event
payload
```

Example:

```text
0ms   session.created
120ms command.input
150ms process.started
800ms stdout
1200ms stdout
5000ms process.exited
```

This makes replay possible.

---

# 71. Replay

Replay should reproduce:

- commands
- timing
- terminal output
- session transitions

But **not blindly execute dangerous commands**.

Replay modes:

```text
visual replay
dry run
interactive
approved execution
```

---

# 72. Export

Users can export:

```text
Plain text
Markdown
JSON
HTML
POD recording
Script
```

Example:

```text
/export session_42 markdown
```

produces a development log.

---

# 73. Share

```text
/share
```

should create a sanitized artifact.

Before sharing:

```text
✓ API keys removed
✓ passwords removed
✓ tokens removed
✓ private paths optionally anonymized
```

This is important because terminal output frequently contains secrets.

---

# 74. Search architecture

Global search should cover:

```text
commands
stdout
stderr
sessions
recordings
projects
Git commits
logs
```

Potentially:

```text
SQLite FTS
```

for fast local full-text search.

---

# 75. Local storage structure

A reasonable layout:

```text
POD/
├── config/
├── database/
│   └── pod.db
├── sessions/
│   ├── session-001/
│   └── session-002/
├── recordings/
├── logs/
├── cache/
├── plugins/
├── runtimes/
└── workspaces/
```

Exact filesystem layout can change during implementation.

---

# 76. Runtime management

This is how POD reduces manual installation.

Instead of telling users:

```text
Install Node
Install Python
Install Git
Install Rust
Install ...
```

POD can have a runtime manager.

Example:

```text
POD Runtime Manager

Node       ✓
Python     ✓
Rust       ✓
Git        ✓
Docker     external
```

POD can provision supported runtimes where redistribution/licensing and platform constraints permit.

For tools it cannot bundle, POD can detect them and provide setup instructions.

---

# 77. Important technical limitation

This part needs to be explicit in the project specification.

You cannot promise:

> "Install POD and literally every existing CLI command in the world works without anything else."

Because commands like:

```text
docker
kubectl
terraform
java
gcc
clang
npm
cargo
```

are backed by substantial runtimes/toolchains.

POD can:

1. implement functionality natively,
2. bundle/provision runtimes,
3. detect external tools,
4. provide adapters,
5. manage installations.

That is the technically honest version of your goal.

---

# 78. Cross-platform architecture

Target:

```text
Windows
macOS
Linux
```

### Windows

Use:

```text
ConPTY
```

for native terminal compatibility.

### Linux

PTY-based execution.

### macOS

PTY-based execution.

The runtime API should abstract platform-specific process handling.

---

# 79. Recommended technology architecture

For this project, I'd use:

```text
Core runtime
→ Rust

Desktop UI
→ Tauri
→ React
→ TypeScript

Database
→ SQLite

Communication
→ IPC
→ WebSocket

Terminal
→ native PTY/ConPTY layer

Plugin system
→ WASM

External API
→ HTTP/WebSocket

AI integration
→ MCP

Remote
→ SSH + WebSocket
```

This is a natural fit for the project.

---

# 80. Core Rust modules

Something approximately like:

```text
pod-core/
├── command/
├── parser/
├── executor/
├── process/
├── session/
├── pty/
├── history/
├── recording/
├── workspace/
├── environment/
├── permissions/
├── plugins/
├── api/
├── mcp/
├── remote/
├── runtime/
└── events/
```

---

# 81. UI architecture

```text
pod-ui/
├── terminal/
├── command-palette/
├── sessions/
├── history/
├── git/
├── diff/
├── logs/
├── processes/
├── ports/
├── http/
├── database/
├── settings/
├── plugins/
├── recordings/
├── replay/
└── components/
```

---

# 82. Event-driven architecture

POD should be event-driven internally.

Example:

```text
process.started
process.stdout
process.stderr
process.exited
session.created
session.attached
session.detached
session.killed
command.executed
history.created
recording.started
recording.stopped
agent.connected
agent.command
```

This makes:

- UI
- API
- MCP
- logging
- recording

all consumers of the same underlying event system.

---

# 83. One execution can have multiple observers

This is a powerful property.

```text
             Session
                │
        ┌───────┼────────┐
        ↓       ↓        ↓
       UI      MCP      Recorder
        │       │        │
        ↓       ↓        ↓
      Human    AI     History
```

So an AI agent can watch a process while the human watches the same process in POD.

No duplicated process.

---

# 84. Example complete workflow

User opens POD.

### Step 1

```text
/new
```

POD creates:

```text
Project session
```

### Step 2

```bash
npm run dev
```

Frontend starts.

### Step 3

```text
Ctrl + Enter
```

Frontend detaches.

### Step 4

```bash
python backend.py
```

Backend starts.

### Step 5

```text
Ctrl + Enter
```

Backend detaches.

### Step 6

```text
docker compose up
```

Database starts.

### Step 7

```text
Ctrl + Enter
```

Now:

```text
Sessions

● frontend :3000
● backend  :8000
● database :5432
```

### Step 8

```text
/history
```

shows every command.

### Step 9

Click `backend`.

You see its live output.

### Step 10

Open Git panel.

You see changes.

### Step 11

External AI connects through MCP.

It sees:

```text
Project:
POD

Sessions:
frontend
backend
database
```

AI can request:

```text
spawn test
```

POD applies the configured permission policy.

---

# 85. AI workflow

External agent:

```text
MCP
 ↓
POD
 ↓
spawn("npm test")
 ↓
session
 ↓
stream stdout
 ↓
agent receives output
```

The AI isn't inside POD.

That's important.

POD remains useful even when no AI is connected.

---

# 86. What POD should NOT be

To keep the architecture clean, POD should **not initially become**:

```text
❌ AI chatbot
❌ general-purpose IDE
❌ browser
❌ full Kubernetes replacement
❌ full GitHub replacement
❌ full Docker Desktop replacement
❌ complete operating system
```

It is fundamentally:

> **Execution environment + terminal + process manager + developer control plane.**

The specialized panels sit around that core.

---

# 87. Development roadmap

## Phase 0 — Architecture

Define:

```text
command model
session model
process model
event model
storage model
permission model
API model
```

Before building UI.

---

## Phase 1 — Runtime MVP

Build:

```text
✓ Rust runtime
✓ command execution
✓ process manager
✓ sessions
✓ PTY
✓ stdout/stderr
✓ stdin
✓ exit codes
✓ process lifecycle
```

---

## Phase 2 — GUI terminal

Build:

```text
✓ terminal editor
✓ cursor
✓ selection
✓ copy/paste
✓ command blocks
✓ scrollback
✓ autocomplete
✓ history
✓ tabs
✓ panes
```

---

## Phase 3 — Persistent sessions

Add:

```text
✓ detach
✓ attach
✓ background processes
✓ session persistence
✓ process tree
✓ restart
✓ kill
✓ global hotkey
```

This is where your original core idea becomes real.

---

## Phase 4 — Local history

Add:

```text
✓ SQLite
✓ command history
✓ stdout/stderr storage
✓ metadata
✓ full-text search
✓ regex search
✓ fuzzy search
✓ history UI
✓ secret redaction
```

---

## Phase 5 — Slash commands

Implement:

```text
/help
/run
/new
/attach
/detach
/kill
/explain
/history
/search
/theme
/keymap
/share
/record
/replay
/save
/export
/plugin
/config
/doctor
/api
```

---

## Phase 6 — Developer tools

Implement:

```text
✓ Git
✓ diff
✓ commit graph
✓ HTTP
✓ JSON/YAML
✓ logs
✓ ports
✓ processes
✓ task runner
✓ environment manager
```

Then:

```text
database
containers
Kubernetes
REPL
```

---

## Phase 7 — Native integrations

Implement/provision:

```text
Git
GitHub
Node
Python
Rust
package managers
```

This is where the "don't install every CLI manually" vision develops.

---

## Phase 8 — External API

Build:

```text
REST
WebSocket
CLI
SDK
authentication
permissions
events
streaming
```

---

## Phase 9 — MCP

Add:

```text
spawn
read
write
resize
signal
kill
attach
detach
history
sessions
```

Then test with external AI agents.

---

## Phase 10 — Recording/replay

Implement:

```text
event recorder
session recordings
replay
export
script conversion
```

---

## Phase 11 — Plugins

Implement:

```text
WASM runtime
plugin manifest
permissions
plugin API
plugin UI
plugin commands
```

---

## Phase 12 — Remote

Implement:

```text
SSH
POD remote runtime
WebSocket
authentication
remote session management
```

---

## Phase 13 — Sandboxing/security

Harden:

```text
permission engine
agent isolation
secret handling
audit logs
sandbox profiles
plugin permissions
API tokens
remote security
```

---

# 88. What the finished POD looks like

Conceptually:

```text
╭──────────────────────────────────────────────────────────────╮
│ POD                                          ● Runtime       │
├──────────────────────────────────────────────────────────────┤
│ [Frontend] [Backend] [Logs] [Git] [+]                       │
├──────────────────────────────┬───────────────────────────────┤
│                              │                               │
│ $ npm run dev                │ Sessions                      │
│                              │                               │
│ VITE ready                   │ ● frontend     :3000          │
│ ➜ Local: localhost:3000      │ ● backend      :8000          │
│                              │ ● postgres     :5432          │
│                              │                               │
│ $                             │ Processes                     │
│                              │ node          4218            │
│                              │ python        8213            │
│                              │ postgres      9122            │
│                              │                               │
├──────────────────────────────┴───────────────────────────────┤
│ > _                                                          │
├──────────────────────────────────────────────────────────────┤
│ Ctrl+Enter  Detach   Ctrl+P Processes   Ctrl+H History       │
╰──────────────────────────────────────────────────────────────╯
```

---

# 89. POD's final feature map

```text
POD
│
├── TERMINAL
│   ├── GUI-grade editing
│   ├── cursor anywhere
│   ├── selection
│   ├── multi-cursor
│   ├── block selection
│   ├── rich copy/paste
│   ├── autocomplete
│   ├── editable history
│   ├── command blocks
│   ├── collapse/copy/rerun
│   ├── regex search
│   ├── fuzzy search
│   ├── tabs
│   ├── split panes
│   ├── drag/rearrange
│   ├── images
│   ├── tables
│   ├── JSON
│   ├── Markdown
│   ├── clickable links
│   ├── clickable files
│   ├── clickable commits
│   └── clickable ports
│
├── COMMAND ENGINE
│   ├── native commands
│   ├── shell compatibility
│   ├── command IR
│   ├── pipelines
│   ├── environment
│   └── task execution
│
├── SESSIONS
│   ├── persistent
│   ├── detach
│   ├── attach
│   ├── multiple concurrent
│   ├── process tree
│   ├── restart
│   ├── kill
│   └── multi-client
│
├── HOTKEY SYSTEM
│   ├── detach/continue
│   ├── command palette
│   ├── process panel
│   ├── custom keymaps
│   └── Vim/Emacs/custom modes
│
├── HISTORY
│   ├── commands
│   ├── stdout
│   ├── stderr
│   ├── exit codes
│   ├── timestamps
│   ├── sessions
│   ├── projects
│   ├── recordings
│   ├── full-text search
│   ├── regex
│   ├── fuzzy search
│   └── secret redaction
│
├── SLASH COMMANDS
│   ├── /help
│   ├── /run
│   ├── /new
│   ├── /attach
│   ├── /detach
│   ├── /kill
│   ├── /explain
│   ├── /history
│   ├── /search
│   ├── /theme
│   ├── /keymap
│   ├── /share
│   ├── /record
│   ├── /replay
│   ├── /save
│   ├── /export
│   ├── /plugin
│   ├── /config
│   ├── /doctor
│   └── /api
│
├── DEV TOOLS
│   ├── Git
│   ├── GitHub
│   ├── diff
│   ├── commit graph
│   ├── HTTP
│   ├── JSON/YAML
│   ├── logs
│   ├── ports
│   ├── processes
│   ├── containers
│   ├── Kubernetes
│   ├── environment
│   ├── secrets
│   ├── tasks
│   ├── databases
│   └── REPLs
│
├── AI INTERFACE
│   ├── MCP
│   ├── REST
│   ├── WebSocket
│   ├── CLI
│   ├── SDK
│   ├── spawn
│   ├── read
│   ├── write
│   ├── resize
│   ├── signal
│   ├── kill
│   ├── streaming
│   ├── events
│   ├── project sessions
│   ├── JSON mode
│   ├── permissions
│   ├── authentication
│   └── audit logs
│
├── RECORDING
│   ├── command recording
│   ├── output recording
│   ├── event recording
│   ├── replay
│   ├── script conversion
│   └── export
│
├── PLUGINS
│   ├── WASM
│   ├── commands
│   ├── panels
│   ├── renderers
│   ├── integrations
│   └── capability permissions
│
├── PLATFORM
│   ├── Windows
│   ├── ConPTY
│   ├── Linux
│   ├── macOS
│   ├── SSH
│   ├── WebSocket
│   └── remote runtime
│
└── SECURITY
    ├── sandbox profiles
    ├── permission system
    ├── agent permissions
    ├── secret protection
    ├── audit logs
    ├── API tokens
    ├── plugin isolation
    └── remote authentication
```

---

# 90. The actual core innovation

I'd define POD's architecture around **four pillars**:

```text
                    POD
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
  UNIFIED         PERSISTENT     OBSERVABLE
  EXECUTION       SESSIONS       HISTORY
       │             │             │
       └─────────────┼─────────────┘
                     ↓
              EXTERNAL CONTROL
                     │
                 API / MCP
```

### 1. Unified execution

Different command ecosystems can be accessed through one environment.

### 2. Persistent sessions

Processes don't force you to keep opening terminals.

### 3. Observable execution

Everything can be inspected, searched, recorded, replayed and exported.

### 4. External control

Humans **and external AI agents** can operate the same runtime through defined APIs.

That last point is particularly important. POD doesn't need to become an AI product. It can become the **execution substrate that AI coding agents use**.

---

# 91. What I would call the MVP

Don't attempt the entire feature tree immediately.

The first serious POD release should be:

```text
POD v0.1

✓ Rust runtime
✓ Tauri GUI
✓ GUI-grade terminal
✓ PTY/ConPTY
✓ command execution
✓ multiple sessions
✓ persistent background processes
✓ detach/attach
✓ global hotkey
✓ tabs
✓ split panes
✓ command blocks
✓ command history
✓ local SQLite storage
✓ stdout/stderr recording
✓ search
✓ /help
✓ /new
✓ /attach
✓ /detach
✓ /kill
✓ /history
✓ /search
✓ process manager
✓ local-first architecture
```

**That alone is already a real product.**

Then everything else becomes layers on top rather than trying to build a gigantic "universal terminal" in one shot.

The crucial architectural decision is to build **POD Runtime first and POD UI second**. If the runtime/session/event/API model is correct, the GUI, CLI, MCP server, AI integrations, remote client, history viewer, recording system, and developer panels can all become different interfaces over the same underlying execution engine. That prevents the project from becoming another terminal emulator with a pile of disconnected features.
