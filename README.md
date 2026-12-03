<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

</div>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <h3 align="center">Cadence</h3>

  <p align="center">
    A desktop workspace where people and AI agents plan, design, and build software together, on your own machine.
    <br />
    <a href="https://github.com/teddycitrus/cadence"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/teddycitrus/cadence/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/teddycitrus/cadence/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#what-it-does">What It Does</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#architecture">Architecture</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#running-it-locally">Running It Locally</a></li>
        <li><a href="#building-the-installer">Building The Installer</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li>
      <a href="#configuration">Configuration</a>
      <ul>
        <li><a href="#working-as-a-team">Working As A Team</a></li>
        <li><a href="#accounts-and-keys">Accounts And Keys</a></li>
      </ul>
    </li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

Cadence puts the whole loop of building software in one app: an issue board,
written plans, visual canvases of your real components, and chats with coding
agents that work on their own branches. People and agents share all of it. An
agent picks up an issue, works in its own workspace, opens a pull request, and
hands off to the next stage, while the people on the team steer, review, and
sign off.

It is built for teams. Teammates join with their own accounts and work the same
board, docs, and canvases live, from the desktop app or a browser. Run Cadence
on your own computer and share it with a click, or run it as a team server that
everyone joins. Either way, agents run through the harnesses you already use
(Claude Code, Codex, Cursor and others) with your own logins or keys, and
nothing goes through a hosted service you did not set up.

### What It Does

- An issue board with stages, sign-off stages that agents cannot move work
  out of, saved views, filters, manual ordering, and bulk actions.
- Agents with their own instructions and triggers: assignment, stage changes,
  labels, schedules, webhooks, GitHub events, and Slack messages, with budgets
  and a run queue.
- Workspaces with several chats each, plan mode, permission prompts, a
  terminal, a file editor with TypeScript code intelligence, a built-in browser,
  and a full git client with pull request checks and reviews.
- Docs with a rich editor, live co-editing, history, diagrams, and canvases
  embedded inline.
- Canvases of your own components and routes, with a style panel, drawing
  tools, comments, design tokens, and screenshot checks that run in CI.
- Teams: members and roles, invites, share links, several organizations, and
  remote computers that connect to a hub.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

- Electron 44
- TypeScript 7, Node 24, Express 5, SQLite (`node:sqlite`)
- React 19, Vite 8, Tailwind CSS 4
- TipTap 3 and Yjs for docs, CodeMirror 6 for code, xterm.js for terminals
- The Claude Agent SDK, and the Agent Client Protocol for other harnesses
- Vitest for tests, electron-builder for installers

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ARCHITECTURE -->
## Architecture

The app is an Electron window around a Cadence server. The server runs as a
child process on Electron's own Node, so heavy work (agent runs, git, dev
servers) never stalls the window, and it shuts down cleanly with the app. A team
server is the same process run on its own (`npm start` or the Docker image), and
a desktop app that joined one opens it instead of starting its own.

A few choices are worth knowing about:

- **Event sourced.** Every change is an event in a SQLite database; the board,
  docs, chats, and canvases are projections of it. History, undo, and live
  updates all come from the same log.
- **One branch per piece of work.** Each workspace is a git worktree on its own
  branch, so several agents and people can work at once without stepping on
  each other. A workspace you create brings along the project folder's
  uncommitted work; an agent's starts from the last commit.
- **Canvases are source.** A canvas is a `*.canvas.tsx` file in your repo that
  lays out frames rendering your real components and routes. Restyling an
  element on the canvas writes the change back to the component's source.
- **Agents see the same tools you do.** Board, docs, canvas, git, browser, and
  Slack tools are served over MCP, so outside agents can connect too, with a
  personal token or OAuth.

```mermaid
flowchart LR
  subgraph Desktop["Desktop app (Electron)"]
    Main["Electron main<br/><sub>picks the port, forks the server</sub>"]
    Win["Window<br/><sub>React interface</sub>"]
  end
  Mate([Teammate in a browser])
  Outside([Outside agent])
  subgraph Server["Cadence server :4317"]
    HTTP["Express + WebSockets<br/><sub>/api, /mcp, terminals, doc sync</sub>"]
    Store["Event store<br/><sub>append, project, notify</sub>"]
    Triggers["Triggers + scheduler<br/><sub>board events, cron, webhooks</sub>"]
    Queue["Run queue<br/><sub>3 runs at once by default</sub>"]
    Engine["Chat engine<br/><sub>sessions, checkpoints, budgets</sub>"]
    WS["Workspaces<br/><sub>one worktree per branch</sub>"]
  end
  DB[("SQLite<br/><sub>cadence.db per organization</sub>")]
  Repo[("Project repo<br/><sub>git worktrees</sub>")]
  Harness(["Claude Code or an ACP harness"])
  Ext(["GitHub, Slack, Linear"])

  Main -- "fork, ready and shutdown over IPC" --> HTTP
  Win -- "REST, WebSockets" --> HTTP
  HTTP -- "web bundle, SSE /api/events" --> Win
  Mate -. "share tunnel or team server" .-> HTTP
  Outside -- "MCP with a token or OAuth" --> HTTP
  HTTP -- "commands" --> Store
  Store --> DB
  Store -- "events after commit" --> Triggers
  Triggers -- "RunQueued" --> Queue
  Queue -- "workspace for the issue" --> WS
  WS -- "git worktree add" --> Repo
  Queue -- "one turn per run" --> Engine
  Engine -- "prompt, board tools" --> Harness
  Harness -- "edits, commands" --> Repo
  Harness -- "tool calls become events" --> Store
  Ext -. "webhooks, PR checks every 60 s, Slack messages" .-> Triggers
```

An agent picking up an issue it was assigned:

```mermaid
sequenceDiagram
  participant U as Cadence interface
  participant A as /api
  participant E as Event store
  participant T as Trigger engine
  participant Q as Run queue
  participant W as Workspaces
  participant C as Chat engine
  participant H as Harness

  U->>A: assign an agent to an issue
  A->>E: AssigneeAdded
  E->>T: AssigneeAdded, after commit
  T->>E: RunQueued, unless the agent caused it or hit 12 runs on the issue this hour
  E->>Q: RunQueued
  Q->>W: workspace for the issue
  W-->>Q: git worktree on the issue's branch
  Q->>E: RunStarted, RunAttached
  Q->>C: runTurn with a prompt built from the run and the issue
  C->>H: open a session in the worktree
  H->>H: read, edit, run commands
  H->>E: board tools, for example comment or move the issue
  E-->>U: domain events over /api/events, streamed text over the bus
  H-->>C: turn done, with cost and turn count
  C-->>Q: outcome
  Q->>E: RunSucceeded or RunFailed
  Note over U,H: The run, its chat, and its branch stay open to review. A sign-off stage holds the issue for a person
```

Rules the server always applies:

1. Every change is appended to the event log and projected into the read models
   in one SQLite transaction. Listeners (triggers, the run queue, the scheduler,
   event streams) hear about it only after the commit.
2. An agent is never triggered by its own actions, and stops being triggered on
   an issue or a Slack thread after 12 runs there in an hour.
3. The run queue starts queued runs of enabled agents up to the concurrency
   setting (3 by default). A run still marked running at startup is recorded as
   failed, interrupted by a restart.
4. Each run is a turn in the agent's chat inside the issue's workspace (or the
   agent's home workspace), so people can open it, steer it, and continue it.
5. Agents, both Cadence's and outside ones on an MCP token, cannot move an issue
   out of a sign-off stage.

Limits that matter:

- Each organization has its own folder (database, secrets, worktrees) behind
  the same HTTP server, so nothing crosses between them.
- The server refuses to listen on a network address until an owner sign-in or
  `CADENCE_API_TOKEN` is set. Terminals, the built-in browser, code
  intelligence sockets, and remote computers are for the owner and admins only.
- A browser that falls more than 4 MiB behind on the event stream is
  disconnected. On reconnect it gets up to 500 missed events, or is told to
  reload.
- Sending a chat message is refused once the organization or the chat's agent
  has used its monthly budget. Sessions run at most 200 turns by default and
  close after 15 idle minutes; the next message resumes them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

- Node 24 or newer, to build and run from source (the installed app can
  install Node for your projects itself)
- Git
- An account or API key for at least one model: a Claude subscription or an
  Anthropic key works out of the box, since Cadence includes Claude Code

The first run checks all three. You can sign in to Claude or paste a key right
there, and Cadence offers to install Node if it is missing.

### Running It Locally

```sh
git clone https://github.com/teddycitrus/cadence.git
cd cadence
npm install
npm run app
```

`npm run app` builds the interface and the desktop bundle, then opens Cadence
in its own window. The first run walks you through setup: what you do, a check
of this machine's tools, a project (start one, open a folder, or clone a
repository), your team, and your first agents.

To work on Cadence itself with live reload, run the server and interface in a
browser instead:

```sh
npm run dev
```

and open `http://localhost:5317`.

### Building The Installer

```sh
npm run package
```

This builds everything and writes an installer to `release/`: an NSIS installer
on Windows, a DMG on macOS, and an AppImage on Linux. Build on the platform you
are targeting. The installers are not code signed yet, so Windows and macOS
will warn on first launch.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE -->
## Usage

```sh
npm run app             # build, then open the desktop app
npm run package         # build the installer into release/
npm run dev             # server and interface with live reload, in a browser
npm start               # the server alone, serving the built interface on :4317
npm run build           # type check, then build the interface to dist/web
npm run build:desktop   # bundle the desktop main process and server to dist/desktop
npm test                # the test suite
npm run lint            # type check
```

Inside the app, everything starts from the left rail: Home, Chats, Issues,
Agents, Docs, and Canvases, with Settings at the bottom. Press `Ctrl+K`
(`Cmd+K` on macOS) to jump anywhere.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONFIGURATION -->
## Configuration

The desktop app keeps its data, logs, and settings in the per-user app data
folder (`%APPDATA%\Cadence` on Windows, `~/Library/Application Support/Cadence`
on macOS, `~/.config/Cadence` on Linux). It serves on port 4317 when that port
is free and remembers whichever port it ends up using, since MCP connections and
share links point at it.

Most settings live in the app, under Settings. When running the server on its
own (`npm start`), these environment variables apply:

| Variable | Default | What it does |
|----------|---------|--------------|
| `CADENCE_PORT` | `4317` | The port to serve on |
| `CADENCE_DATA_DIR` | `./data` | Where the database, worktrees, and settings live |
| `CADENCE_HOST` | `127.0.0.1` | The address to listen on |
| `CADENCE_API_TOKEN` | not set | A token every API call must carry |
| `CADENCE_TRUST_LOCAL` | on without a token | Treat requests from this machine as the owner |

Cadence refuses to listen on a network address until a password or
`CADENCE_API_TOKEN` is set, so a team server is never left open by accident.

### Working As A Team

There are two ways to let teammates in, and both make everyone sign in with
their own account:

- **Share this computer.** In Settings > Members, the owner turns on sharing.
  Cadence gets a public HTTPS address through a free Cloudflare tunnel (a new
  address each time, or a fixed one from your own Cloudflare account), and
  invite links use it. It works while your computer is on.
- **Run a team server.** Deploy Cadence with Docker (or Railway, Fly.io, or any
  VPS) so it is always on. Teammates join it from the desktop app under
  Settings > Preferences, or open it in a browser. See
  [docs/team-server.md](docs/team-server.md).

Teammates on other computers see live canvas previews too: each preview gets
its own temporary address, so a project's code never runs on Cadence's own.

### Accounts And Keys

Cadence has no hosted service and no account of its own. Everything it talks
to uses your own sign-in or key, entered in the app and kept on your machine
(in the data folder, never sent to the browser or to other team members).

| For | Where | What it takes |
|-----|-------|---------------|
| Claude Code | Settings > Providers | Sign in with your Claude account, or an `ANTHROPIC_API_KEY` (and optional `ANTHROPIC_BASE_URL`) |
| Codex | Settings > Providers | Sign in with your ChatGPT account, or an `OPENAI_API_KEY` |
| Cursor, Grok, OpenCode | Settings > Providers | Their own sign-in once installed, or `CURSOR_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY` |
| GitHub | Settings > GitHub | A personal access token, or your `gh` CLI login |
| Slack | Settings > Integrations | A bot token and an app-level token from your own Slack app |
| Linear | Settings > Integrations | A Linear API key |
| Figma | Settings > Integrations | A Figma personal access token |
| Email invites | Settings > Members | Your SMTP server |
| MCP servers | Settings > Integrations | Whatever each server needs |

Keys can also be set for one model only, under Keys per model. The usual
environment variables (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GITHUB_TOKEN`
or `GH_TOKEN`) work too when running the server yourself, and
`CADENCE_CLAUDE_CLI` points Cadence at a different `claude` binary.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Issue board, stages, and agents with triggers and budgets
- [x] Workspaces with chats, terminal, files, browser, and git
- [x] Docs with live co-editing
- [x] Canvases with source write-back and screenshot checks in CI
- [x] Teams, share links, organizations, and remote computers
- [x] Sharing from your computer, and a deployable team server
- [x] Desktop app with an installer
- [x] Automatic updates from GitHub releases
- [ ] Code signing
- [x] An app icon and loading animation
- [ ] Hosted remote computers

See the [open issues](https://github.com/teddycitrus/cadence/issues) for the
full list.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are welcome. Fork the repo, create a feature branch, and open a
pull request.

```sh
git checkout -b feature/your-feature
git commit -m "Add your feature"
git push origin feature/your-feature
```

Please run the tests and the type check first:

```sh
npm test
npm run lint
```

Keep files under 500 lines, and validate input wherever it crosses into the
server.

> **Note:** Agents run real commands in your repositories with the permissions
> you give them. Review an agent's instructions and permission mode before
> enabling it, especially on a shared machine.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Project Link: [https://github.com/teddycitrus/cadence](https://github.com/teddycitrus/cadence)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & BADGES -->
[contributors-shield]: https://img.shields.io/github/contributors/teddycitrus/cadence.svg?style=for-the-badge&cacheSeconds=60
[contributors-url]: https://github.com/teddycitrus/cadence/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/teddycitrus/cadence.svg?style=for-the-badge&cacheSeconds=60
[forks-url]: https://github.com/teddycitrus/cadence/network/members
[stars-shield]: https://img.shields.io/github/stars/teddycitrus/cadence.svg?style=for-the-badge&cacheSeconds=60
[stars-url]: https://github.com/teddycitrus/cadence/stargazers
[issues-shield]: https://img.shields.io/github/issues/teddycitrus/cadence.svg?style=for-the-badge&cacheSeconds=60
[issues-url]: https://github.com/teddycitrus/cadence/issues
[license-shield]: https://img.shields.io/github/license/teddycitrus/cadence.svg?style=for-the-badge&cacheSeconds=60
[license-url]: https://github.com/teddycitrus/cadence/blob/main/LICENSE
