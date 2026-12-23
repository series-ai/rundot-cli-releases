# RUN.world CLI

A command-line interface tool for managing HTML5 games on the RUN.world platform. This CLI helps developers create, update, and manage their games efficiently.

Looking for the SDK API docs? They ship inside the `@series-inc/rundot-game-sdk` npm package — run `npx rundot-sdk-setup` in your game project to install them (the CLI does not download docs).

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Progress output](#progress-output)
- [Commands](#commands)
  - [login](#login)
  - [init](#init)
  - [deploy](#deploy)
  - [predeploy](#predeploy)
  - [list-games](#list-games)
  - [update](#update)
  - [skills](#skills-commands)
  - [ai setup](#ai-setup)
  - [game](#game-commands)
  - [store-page](#store-page-commands)
  - [generate](#generate-commands)
  - [analytics](#analytics-commands)
  - [intel](#intel-commands)
  - [socials](#social-launch-packet-commands)
  - [leaderboard](#leaderboard-commands)
  - [rooms](#rooms-commands)
- [Usage Examples](#usage-examples)
- [Troubleshooting](#troubleshooting)

## Installation

### Quick Install (Recommended)

#### macOS/Linux

Install RUN.world CLI with a single command:

```bash
curl -fsSL https://github.com/series-ai/rundot-cli-releases/releases/latest/download/install.sh | bash
```

The installer will:

- Automatically detect your OS and architecture (supports x64 and ARM64)
- Download the correct binary
- Install it to `~/.local/bin` (user directory, no sudo required)
- Make it executable and ready to use
- Automatically add the install directory to your PATH if needed

#### Windows (PowerShell)

```powershell
irm https://github.com/series-ai/rundot-cli-releases/releases/latest/download/install.ps1 | iex
```

The installer will:

- Automatically detect your architecture (supports x64 and ARM64)
- Download the correct binary
- Install it to `%LOCALAPPDATA%\Programs\Rundot`
- Optionally add the installation directory to your PATH (you'll be prompted)

#### Verify Installation

After installation, verify that RUN.world CLI is installed correctly:

```bash
rundot --help
```

You should see the list of available commands and options.

## Quick Start

### Publishing a NEW game to RUN.world

```bash
# 1. Login to RUN.world (required for authentication)
rundot login

# 2. Start a game from a template (downloads it, registers the game, writes game.config.prod.json)
rundot init --template 2d-pixi my-game

# 3. Try it locally
cd my-game
npm install
npm run dev

# 4. Build and deploy your game
npm run build
rundot deploy

# List your games
rundot list-games
```

## Configuration

### Authentication

Before using the CLI, you need to authenticate with your RUN.world account:

```bash
rundot login
```

This will open a browser window for you to sign in with your RUN.world credentials. The CLI saves your session locally in `~/.rundot/` (or `%APPDATA%\.rundot\` on Windows) and automatically refreshes its short-lived authentication token when needed.

You can also authenticate using an API key or a refresh token as alternatives to browser-based authentication. To create, list, regenerate, or revoke per-game API keys, see [`game api-keys`](#game-api-keys).

**Login Options:**

- `--api-key-stdin`: Read the API key from stdin (preferred for headless/CI — keeps the key out of shell history). Example: `printf '%s' "$RUNDOT_API_KEY" | rundot login --api-key-stdin`
- `--api-key`: **Discouraged.** Passes the API key as a command-line argument, which leaks it into shell history and the process list. Prefer `--api-key-stdin`.
- `--refresh-token`: **Discouraged.** Passes a long-lived refresh token on the command line (same shell-history leak).
- `--env`: Specify the environment to login to (Series-internal)

**Credential storage:** The CLI saves your session locally under `~/.rundot/` (or
`%APPDATA%\.rundot\` on Windows). It automatically refreshes its short-lived
authentication token when needed. The CLI never stores your password directly.

### Game Configuration

The CLI uses a `game.config.prod.json` file to store your game's configuration:

```json
{
  "gameId": "your-game-id",
  "relativePathToDistFolder": "./dist",
  "usesPreloader": false,
  "orientation": "landscape",
  "platformFit": "both",
  "fullscreenEnabled": true
}
```

> `usesPreloader` is deprecated. `false` (the default) lets the host reveal your game as soon as it is ready.

`fullscreenEnabled` lets the deployed game version use the host fullscreen
System API. The default value is `true`. Set it to `false` to opt out. A change
takes effect with the next deployed version. An older CLI does not send this
field, so the server applies the default to versions it uploads.

`platformFit` declares which devices your game plays well on: `mobile`,
`desktop`, or `both`. It is optional — leave it out and your game is offered
everywhere, exactly as before. When it is set, players on a device class your
game doesn't fit won't be offered it while browsing the catalog (rows,
recommendations); search still finds it and a shared or direct link still opens
it. The value is shown on your game's page, and RUN may adjust it after review
— your game's page in Studio shows when it has. Set it with `rundot game set-platform-fit`, or pass
`rundot deploy --platform-fit <value>` to set it for one deploy (the flag
overrides the file and is saved back to it). It takes effect once the upload is
ready, including for private builds. A deploy without it keeps your earlier answer; to drop a
`mobile` or `desktop` claim, set `both`. An unrecognized value fails the deploy
rather than being ignored.

This file is created automatically when you run `rundot init` and makes future deployments easier by storing your game ID and build path.

### Data Storage Locations

The RUN.world CLI stores configuration data in the following locations:

- **Session data**: `~/.rundot/` (macOS/Linux) or `%APPDATA%\.rundot\` (Windows)
- **Game configuration**: `game.config.prod.json` in your project directory
- **Project-local config & marketing**: the visible `rundot/` folder in your project directory (server config, `marketing/`, `cli_hooks.json`, `simulation/`). The legacy hidden `.rundot/` folder is still read; run `rundot migrate-config` to rename it to `rundot/`.

## Progress output

Long-running commands show an animated status with phase or percentage updates
when the terminal supports ANSI rendering. In redirected output, CI, agent
shells, or terminals such as `TERM=dumb`, `rundot` prints a plain elapsed-time
heartbeat every 10 seconds instead.

Progress is written to stderr in the plain fallback. Pre-command hook output
(for example the SDK version line from `rundot/cli_hooks.json`) is also a
notice on stderr. When stdout is redirected, the update-available notice goes
to stderr as a single line. Command results remain on stdout, so redirects and
machine-readable output such as `--json` and `marketing --format csv` can be
consumed without notices mixed into the payload.

## Commands

> **Note:** The `--env` flag is internal to Series and is hidden from external creators' `--help`.

### login

Authenticate with your RUN.world account. Supports three authentication methods: browser-based (default), API key, or refresh token.

```bash
rundot login
```

**Options:**

- `--api-key-stdin`: Read the API key from stdin (preferred — keeps it out of shell history). Mint one with [`rundot game api-keys create`](#game-api-keys).
- `--api-key`: **Discouraged** (shell-history leak). Pass the API key on the command line. Prefer `--api-key-stdin`.
- `--refresh-token`: **Discouraged** (shell-history leak). Refresh token for direct authentication.
- `--env`: Specify the environment to login to (Series-internal)

**What it does:**

1. Authenticates via browser, API key (stdin or flag), or refresh token
2. Saves your session locally under `~/.rundot/`
3. Automatically refreshes your short-lived authentication token when needed

**Note:** You need to login before using commands like `init`, `deploy`, `import`, and `list-games`.

### init

Starts a new game from a template, or registers an existing project. This is the first command you should run when setting up a new game.

```bash
rundot init --template 2d-pixi my-game   # new game from a template, into ./my-game
rundot init                              # in an empty directory: pick a template
rundot init --name "My Game"             # in an existing project: register it
```

**Arguments:**

- `directory` (optional, with `--template` only): Where to put the template. Defaults to the current directory, which must be empty. A named directory must be empty or not exist yet.

**Options:**

- `--template`: Template to start from: `2d-pixi` (2D Starter Kit: Pixi.js v8 + React + Tailwind), `3d-react` (3D Starter Kit: Three.js), `csn-runner` (Endless Runner), `csn-launcher` (Launcher), `tower-defense` (Tower Defense). Templates are served from the RUN module store.
- `--name`: The name of your game
- `--description`: Description of your game
- `--build-path`: Path to your game's distribution/build folder
- `--uses-preloader`: **[Deprecated]** Whether the host keeps its loading screen up until your game calls `hideLoadScreen()`
- `--override`: Should override old game config file if it exists
- `--env`: Environment to create the game in (Series-internal)

**What it does:**

1. With `--template`, downloads the template into the target directory
2. With no `--template` in an empty directory, lists the templates: an interactive terminal picks one; a non-interactive run prints the ids and exits 1, asking for `--template <id>`
3. Prompts for game details (name, description, build path) if not provided. Non-interactive runs need `--name`.
4. Creates a new game on RUN.world
5. Creates a `game.config.prod.json` file in the project directory with the game ID and settings

In a directory that already has a project, `init` registers that project (steps 3–5).

`init` does not run `npx rundot-sdk-setup`; templates ship their own `CLAUDE.md`. Run it yourself to copy the full SDK docs into `rundot/docs/`.

**Interactive Mode:**
If you don't provide options, the CLI will prompt you for:

- Game Name
- Game Description
- Path to game build folder (default: `./dist`)

### import

Registers an existing project directory with RUN. For recognized Vite/npm web projects, optionally wires the RUN game SDK (dependency, Vite plugins, entry import) after explicit consent. Other project shapes register only and print guidance. Does not copy project files or invent import counts.

```bash
rundot import ./my-game --yes
rundot import ./my-game --name "Glacier Run" --yes
```

**Options:**

- `dir` (argument): Path to the existing project directory
- `--name`: Game name (defaults to `package.json` name when present)
- `--description`: Game description
- `--yes` / `-y`: Skip the confirmation prompt (required non-interactively)
- `--env`: Environment to create the game in (Series-internal)

**What it does:**

1. Detects whether the target is a constrained Vite/npm web project that can be auto-wired
2. Asks for consent, then creates a durable `rundot/.import-journal.json` with an idempotency key
3. Creates the remote game (retries reuse the same key; no duplicate games)
4. Applies planned SDK wiring when supported, then writes `game.config.<env>.json` atomically
5. Clears the journal after success

### deploy

Deploys a new version of your game. This is the main command for publishing updates.

```bash
rundot deploy
```

**Options:**

- `--requires-liveops`: Require a LiveOps server config for this build before the public tag can change.
- `--game-id`: The game ID to deploy (reads from `game.config.prod.json` if not provided)
- `--build-path`: Path to your game's distribution/build folder
- `--bump`: Version bump type - `major`, `minor`, or `patch` (default: `minor`)
- `--uses-preloader`: **[Deprecated]** Whether the host keeps its loading screen up until your game calls `hideLoadScreen()`
- `--public`: Make this version visible on the explore page
- `--changelog`: Release notes for this version (markdown), shown on the game's About tab
- `--changelog-file`: Read the release notes from a file instead of `--changelog`. Mutually exclusive with it. For headless callers that shouldn't put creator-authored prose on a command line
- `--json`: Print the result as a single JSON line instead of the human summary (see below)
- `--close-rooms`: After the deploy, close the game's rooms still on an older bundle and report the result, like `rundot rooms close --outdated --yes` (see [Live multiplayer rooms](#live-multiplayer-rooms-after-a-deploy))
- `--env`: Environment to deploy to (Series-internal)

**Version Bumping:**

Until a game's first public build, private builds count `0.1.0`, `0.1.1`, … whatever `--bump` says, and the first `--public` deploy ships as `1.0.0`. After that:

- `major`: 1.0.0 → 2.0.0 (breaking changes)
- `minor`: 1.0.0 → 1.1.0 (new features)
- `patch`: 1.0.0 → 1.0.1 (bug fixes)

**What it does:**

1. Zips your game distribution folder
2. Uploads the new version to RUN.world storage
3. Creates a new version entry for your game
4. Updates the `dev` tag to point to the new version
5. Writes the `kitId` and `keywords` from your game config to the game
6. Optionally submits the version for review to go public (visible in explore page). If the game has no keywords yet, RUN picks some shortly after. Deploy prints the tags the game has when the submission goes through (`Tags (picked by RUN): ...` plus the `rundot game set-keywords` line to change them when RUN chose them). See [Game keywords](#game-keywords)
7. Returns the share URL for both public and unlisted access, with a scannable QR code printed in the terminal

**Machine-readable output (`--json`):**

With `--json`, the human summary (version/share-URL labels, QR code, next-step
hints) is replaced by a single JSON line — always the last JSON object the
command prints, so a caller can scan stdout backwards for it without depending
on the ordering of other output.

```json
{"success":true,"gameId":"abc123","version":"1.0.1","shareUrl":"https://run.world/g/xyz","visibility":"private"}
```

`visibility` is the tag the deploy actually wrote: `private` for a default
unlisted deploy, `review` for `--public` (the `public` tag is written by the
review process, not by deploy).

On a `--public` deploy the line also carries the game's tags after the review
submission: `keywords` (array), `keywordsSource` (`"auto"` when RUN picked
them, `"creator"` when you set them; omitted when unknown), as stored when the
submission went through. RUN's picks for a game with no keywords land shortly
after, so they aren't in this line; `rundot game info` shows them. They're omitted on unlisted deploys and when the server doesn't report them.
Best-effort warnings (for example a failed keyword sync) go to stderr under
`--json`.

On failure the command prints a JSON error line and still exits 1:

```json
{"success":false,"error":"GameToLargeException: Game file is too large"}
```

<a id="live-multiplayer-rooms-after-a-deploy"></a>
**Live multiplayer rooms after a deploy:**

A deploy never prompts about rooms. Live rooms keep running the bundle they started on until they close.

- When the build carries a room server (`server-bundle.js` or `rooms.config.json`), the deploy then prints how many live rooms are still on an older bundle, with `rundot rooms close --outdated`. This is best effort: it gives up silently after a few seconds or on any error, and never changes the exit code. Right after a deploy the new tag can take a moment to be visible, so the count may be low.
- `--close-rooms` is the opt-in: after the deploy, it closes the outdated rooms without prompting and reports per instance, as `rundot rooms close --outdated --yes` does. With nothing outdated it says so. If the close fails, the deploy still exits 0, and a warning prints the command to retry: the deploy itself succeeded, and a non-zero exit would make CI retry the deploy.
- Under `--json`, both write to stderr, so stdout stays the one JSON line.

**Example:**

```bash
# Deploy with default settings (uses game.config.prod.json)
rundot deploy

# Deploy with a patch bump
rundot deploy --bump patch

# Deploy and make public immediately
rundot deploy --public

# Headless / CI deploy with machine-readable output
RUNDOT_SKIP_UPDATE_CHECK=1 rundot deploy \
  --game-id abc123 --build-path ./dist \
  --bump patch --json --changelog-file ./notes.md
```

### predeploy

Check a built game on your machine before upload.

```bash
rundot predeploy --phase dist --strict --json
```

The `browser-webview-compatibility` check reports the path and location of top-level await and unguarded `structuredClone` calls. It also checks `Promise.allSettled` and `queueMicrotask` in local workers and in documents where the shim cannot add the compatibility script. It examines built JavaScript and executable inline scripts. It follows local module imports, including Vite's deferred module entries, and literal worker URLs. For computed imports with a local path prefix, it uses the fixed text in the import to find possible local modules. It recognizes direct `typeof` guards and optional calls on members such as `window.structuredClone?.(state)`. Other computed URLs and remote scripts can escape the check. This check covers a fixed set of WebView features.

The same rule runs during deploy. A finding is a warning by default. `--strict` in predeploy, `--preflight-strict` in deploy, or `failOn: warning` in the preflight config makes warnings block. Studio's deploy output shows blocking findings.

### list-games

Lists all your games on RUN.world.

```bash
rundot list-games
```

**Options:**

- `--env`: Environment to list games from (Series-internal)

**Output includes:**

- Game ID
- Game name
- Current version
- Last update timestamp

### update

Update the RUN.world CLI to the latest version.

```bash
rundot update
```

**Options:**

- `--beta`: Switch to the beta update channel
- `--stable`: Switch to the stable update channel

**What it does:**

1. Checks your current installed CLI version
2. Fetches the latest version available from GitHub releases
3. If a newer version is available, automatically downloads and installs it
4. If you're already on the latest version, informs you that no update is needed

**How it works:**

- Automatically detects your operating system (Windows, macOS, or Linux) and architecture (x64 or ARM64)
- Downloads the appropriate binary package for your platform
- Replaces your current installation with the new version
- Creates a backup of the old executable (.bak file)
- The update process is automatic and seamless

**Automatic updates:** when you run a command and a newer version is available, the CLI installs it and then runs your command with the new version. Progress messages go to stderr, so `--json` output stays clean. If the update fails, your command runs with the current version. To turn automatic updates off and only show a notification, set `RUNDOT_NO_AUTO_UPDATE=1` (or `true`).

**Skipping the automatic check:** set `RUNDOT_SKIP_UPDATE_CHECK=1` (or `true`)
to suppress the passive check entirely — no GitHub request, no notification, no automatic update.
Intended for headless callers: the check is unauthenticated (GitHub allows 60
requests/hour per IP), so it rate-limits on shared CI or container egress IPs,
and nothing automated can act on the notice anyway. The explicit `rundot
update` command is unaffected.

**Declaring the calling surface:** set `RUNDOT_CHANNEL=studio` when the CLI runs
on someone's behalf rather than from their own terminal — Studio invoking it in a
build container, for instance. It sets both the publish channel
(`x-rundot-channel`) and the spend attribution (`x-consumer`, which tags
`credit_event`), so the two cannot drift. Only `studio` is recognised; anything
else, including unset, is `cli`.

## Skills Commands

RUN ships a set of public AI skills (`SKILL.md` guides your coding agent reads —
Claude Code, Codex, Cursor, Pi) for building, deploying, and monetizing games.

The skills come from the **RUN skills registry** (`GET /v1/creator-skills` on
the active environment's server), the same table Studio reads, so a skill change
reaches creators without a CLI release. Skills commands need the network
(except `uninstall`) and no login. Install copies each skill into your agent's skills directory
(`.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.pi/skills/`), and a
ledger under `rundot/skills/installed.json` records a checksum of every file so
updates never overwrite edits you've made — your changes are always preserved
unless you pass `--force`.

Each skill has a CLI status in the registry: `on`, `beta` or `off`. `ai setup`
and `skills install` with no name install the `on` skills. A `beta` skill shows
in `skills list` labelled beta and is installed only by naming it
(`rundot skills install <id>`); once installed it is updated like any other.

The catalog has four classes of skill:

- **`rundot-cli`** — one router skill for the CLI itself: `SKILL.md` plus
  `references/<area>.md` (deploy, setup/auth, builds/versions, generate/assets,
  player data, skills/agents, marketing, troubleshooting). Any command that ships
  in the binary is documented here, not in its own skill.
- **Coaching / subject-area skills** — `rundot-game-coach` routes by lifecycle
  stage into `rundot-analytics`, `rundot-ftue-onboarding`, `rundot-retention`,
  `rundot-monetization-iap`, `rundot-monetization-ads`,
  `rundot-monetization-store`, `rundot-polish-feel`,
  `rundot-marketing-ua-analysis`, `rundot-marketing-assets`,
  `rundot-marketing-social`, `rundot-market-intel`, `rundot-multiplayer`,
  `rundot-syncplay`.
- **Game-feature implementations** — `rundot-feature-*`: copy-in TypeScript
  templates with integration guides, one skill per system.
- **References** — `rundot-sdk`, `rundot-new-game`.

The dividing line: **a skill that documents a CLI command group is a reference of
`rundot-cli`; a skill that documents game code, SDK behavior, or design strategy
stays its own skill.**

**Retiring a skill.** Set its CLI status to `off` in the registry. The seed
script marks every skill in the folder CLI `on`, so until the admin screen
ships, a retired skill also leaves the folder and `manifest.json` before the next seed. `ai setup`, `skills install`,
`skills update` and the nudge remove an installed skill the registry no longer
offers, through the same edit-preserving path `skills uninstall` uses — files the
creator edited are kept, empty dirs are pruned, and the ledger row is narrowed to
the survivors. `--force` is never used for a prune. The user-visible line is
`Removed N retired RUN skill(s).` A file a new version of a skill drops is
removed the same way.

**Adding a skill.** A brand-new `on` skill doesn't install itself. The
nudge reports it (`N new RUN skill(s) available — run 'rundot ai setup' to
install them.`) so an existing install can pick it up; `ai setup` /
`skills install` do the writing.

Until the admin screen ships, skill content is edited under
`venus_cli/Assets/Skills/` (one folder per skill + `manifest.json`) and copied
into each environment's registry with `node scripts/creator-skills/seed.mjs
--env <env>`, run from the repository root. The seed reads the git index, so
stage your skill edits first. The `systems/`, `shared/`, `docs/`, and
`references/run-sdk-notes.md` payloads inside the feature/new-game/sdk skills
are **generated** — vendored from the private
[run-game-helpers](https://github.com/series-ai/run-game-helpers) repo by
`node scripts/vendor-game-helpers.mjs <path-to-checkout>` (provenance:
`Assets/Skills/vendored-game-helpers.json`). Never edit vendored payload by
hand; change the source repo and re-run the script. `SKILL.md` files are
hand-authored and owned here.

**Syncing with run-game-helpers.** `vendored-game-helpers.json` pins the exact
source commit the payload was scraped from. CI can't reach the private repo, so
drift is checked on demand against a local checkout:

```bash
node scripts/vendor-game-helpers.mjs --check ../run-game-helpers   # what would change?
node scripts/vendor-game-helpers.mjs        ../run-game-helpers   # re-vendor + re-pin
```

`--check` compares the pin to the checkout's `HEAD`, lists the payload files
that changed between them, and exits non-zero on drift (0 when up to date) —
so it works in a pre-release script. It never writes anything. After a real
re-vendor, **re-read the file map in each affected skill's `SKILL.md`**: the
script deliberately doesn't touch `SKILL.md`, so a system that gains or loses a
file needs that table updated by hand.

Both modes also verify the script's `FEATURE_SYSTEMS` table (which skills carry
`shared/serverTime.ts` and `references/run-sdk-notes.md`) against what the source
actually imports, and refuse to run on a mismatch — otherwise a system that
starts importing the SDK upstream would silently ship without its SDK notes.

### ai setup

The one-command front door. Auto-detects which coding agents you use (from
`.claude/`, `.agents/`, `.cursor/`, `.pi/`, or `CLAUDE.md`) and installs every
non-beta RUN skill for them at project scope. Falls back to Claude if nothing is detected.

```bash
rundot ai setup            # confirm the detected agents, then install
rundot ai setup --yes      # install without prompting
```

### skills list

Lists every skill the registry offers, beta ones labelled, and, per agent, its
install state for the resolved scope: `not-installed`, `installed` (matches the
latest version), `needs-update` (an unmodified install of an older version), or
`modified` (you edited it).

```bash
rundot skills list
rundot skills list --scope user --json
```

### skills install

Installs a named skill, beta ones included (or every non-beta skill if omitted). With no `--agent`, it installs
for every detected agent, falling back to Claude when none are detected.

```bash
rundot skills install                          # every non-beta skill, detected agents
rundot skills install rundot-cli               # one skill
rundot skills install --agent cursor --agent claude
rundot skills install --scope user             # install into your home dir
```

**Options:** `--agent <id>` (repeatable), `--scope project|global`, `--force`
(overwrite files you've edited), `--json`.

### skills update

Installs the latest version over skills already tracked in the ledger,
preserving any files you've edited (unless `--force`). Never installs new skills —
an empty ledger is a no-op.

```bash
rundot skills update
rundot skills update rundot-cli --agent claude
rundot skills update --force                    # take the latest version everywhere
```

### skills uninstall

Removes tracked skill files. Files you've edited are left on disk and reported
(not deleted) unless `--force`.

```bash
rundot skills uninstall rundot-cli --agent claude --yes
```

**Options:** `--agent <id>` (repeatable), `--scope project|global`, `--yes`,
`--force`, `--json`.

## Game Commands

Advanced commands for managing your game are available under the `game` subcommand.

### game create

Creates a new game on RUN.world. This is an alias for `init` under the `game` subcommand, including `--template` and the `directory` argument.

```bash
rundot game create
```

**Options:**

- `--name`: The name of your game
- `--description`: Description of your game
- `--build-path`: Path to your game's distribution/build folder
- `--uses-preloader`: **[Deprecated]** Whether the host keeps its loading screen up until your game calls `hideLoadScreen()`
- `--override`: Should override old game config file if it exists
- `--env`: Environment to create the game in (Series-internal)

### game info

Prints detailed information about your game.

```bash
rundot game info
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to fetch info from (Series-internal)

**Output includes:**

- Game ID
- Name
- Description
- Created date
- Latest version
- Tags and their configurations

### game configure

Update the local game configuration file.

```bash
rundot game configure
```

**Options:**

- `--game-id`: The game ID
- `--build-path`: Path to your game's distribution/build folder
- `--uses-preloader`: **[Deprecated]** Whether the host keeps its loading screen up until your game calls `hideLoadScreen()`
- `--env`: Environment to use (Series-internal)

**What it does:**
Creates or updates the `game.config.prod.json` file in your current directory. If you don't provide `--uses-preloader`, it prompts: **[Deprecated]** whether the host keeps its loading screen up until your game calls `hideLoadScreen()`.

### game set-name

Updates the name of your game right away. To change it through the store page draft (it goes live when you submit the draft), use [`rundot store-page set --name`](#store-page-commands).

```bash
rundot game set-name "New Game Name"
```

**Arguments:**

- `name`: The new name for your game

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to update (Series-internal)

### game set-description

Updates the description of your game right away. To change it through the store page draft, use [`rundot store-page set --description`](#store-page-commands).

```bash
rundot game set-description "New description"
```

**Arguments:**

- `description`: The new description for your game

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to update (Series-internal)

### game list-versions

Lists all versions of your game.

```bash
rundot game list-versions
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to list versions from (Series-internal)

### game comments

Lists active player comments and replies on your game (newest first), including thread summary counts, pinned state, likes, creator hearts, and author usernames. Deleted comments and moderation internals are omitted. Requires an owner/editor login (`rundot login`) or the game's `rk_` deploy key (`rundot login --api-key-stdin`).

```bash
# Read the newest page for the game in the current directory
rundot game comments

# Save a 50-item JSON page to a file
rundot game comments --game-id "$GAME_ID" --limit 50 --json > comments.json

# Continue to the next page using nextCursor
rundot game comments --game-id "$GAME_ID" --cursor "$NEXT_CURSOR" --json

# Inspect a single top-level comment thread and its active replies (oldest first)
rundot game comments --thread "$COMMENT_ID"
```

**Options:**

- `--game-id`: Game ID (defaults to `game.config.<env>.json` in the current directory)
- `--limit <count>`: Comments per page, `1`–`50` (default: `25`)
- `--cursor <cursor>`: Pagination cursor from a previous page for the same game, environment, and `--thread`
- `--thread <comment-id>`: Top-level comment ID to inspect with its active replies oldest-first
- `--json`: Print one camelCase JSON page object to stdout (diagnostics go to stderr)
- `--env`: Environment to target (Series-internal)

### game comments reply

Replies to a player comment on your game. The reply posts as the signed-in account (or as the creator of the `rk_` key), with the same rules as a reply from the app: length limit, allowed links only, moderation, and notifications to the player. The app shows the Creator mark only when that account owns the game. Replies to a reply are filed under the top-level comment. Requires an owner/editor login or the game's `rk_` deploy key, and community guidelines accepted in the app. Limit: 5 comments per minute per account.

```bash
# Find the comment, then reply to it
rundot game comments --thread "$COMMENT_ID"
rundot game comments reply "$COMMENT_ID" --message "Thanks! Fixed in the next build."

# Print the created comment as JSON
rundot game comments reply "$COMMENT_ID" -m "Thanks!" --game-id "$GAME_ID" --json
```

**Options:**

- `<comment-id>`: ID of the comment to reply to (from `rundot game comments`)
- `-m`, `--message <text>`: Reply text (required)
- `--game-id`: Game ID (defaults to `game.config.<env>.json` in the current directory)
- `--json`: Print the created comment as one JSON object to stdout (diagnostics go to stderr)
- `--env`: Environment to target (Series-internal)

The command sends the reply once and never retries. After a network error, timeout, or unreadable response, the reply may already exist: look at the top of `rundot game comments --game-id <id> --env <env>` (newest first) before you run it again.

### game upload-build

Uploads a new build of your game without updating tags. Use this for advanced workflows where you want to upload a version but configure tags separately.

```bash
rundot game upload-build
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--build-path`: Path to your game's distribution/build folder
- `--bump`: Version bump type - `major`, `minor`, or `patch` (default: `minor`)
- `--uses-preloader`: **[Deprecated]** Whether the host keeps its loading screen up until your game calls `hideLoadScreen()`
- `--env`: Environment to upload to (Series-internal)

**Note:** After uploading, you'll need to run `rundot game update-release` to make the version accessible.

### game list-server-configs

Lists all server configs for your game.

```bash
rundot game list-server-configs
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to list configs from (Series-internal)

### game upload-server-config

Uploads a new server config for your game.

```bash
rundot game upload-server-config
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to upload to (Series-internal)

### game list-runtime-configs

Lists all runtime configs for your game.

```bash
rundot game list-runtime-configs
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to list configs from (Series-internal)

### game set-public

Sets your game visible on the explore page in RUN.world.

```bash
rundot game set-public
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--version`: Which version to set public (latest by default)
- `--env`: Environment to update (Series-internal)

**What it does:**
Makes your game discoverable in search results and visible on your public profile. The share URL and a scannable QR code are printed in the terminal, followed by the game's tags (and, when RUN just picked them, how to change them).

### Game keywords

Keywords (tags) drive search and recommendations. If a game has none when it's submitted for review, RUN picks some; once you set your own, RUN leaves them alone. `rundot game info` shows the current list, marked `(picked by RUN)` when RUN chose it.

```bash
rundot game set-keywords "cozy,puzzle,farming"   # replace the whole list
rundot game add-keywords "retro,sim"             # append to the current list
rundot game remove-keywords "puzzle"             # drop keywords (case-insensitive)
rundot game suggest-keywords                     # print suggestions; changes nothing
```

`add-keywords` and `remove-keywords` take a comma-separated list, ignore case when matching, and keep `game.config.prod.json` in step when it exists. `rundot game delete-keyword <keyword>` is the single-keyword form of `remove-keywords`.

### game set-private

Hides your game from the explore page in RUN.world.

```bash
rundot game set-private
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to update (Series-internal)

**Note:** The game will still be accessible via its share link, but won't appear in search results.

### game list-releases

Lists all releases for your game. For each release, the share URL and a scannable QR code are shown in the terminal.

```bash
rundot game list-releases
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to list releases from (Series-internal)

> **Note:** `rundot game list-tags` is retained as a backwards-compatible alias.

### game update-release

Updates or creates a release for your game. Releases point named labels (such as `dev`, `private`, `review`, `public`) to specific versions with optional configurations.

```bash
rundot game update-release <release-name>
```

**Arguments:**

- `release-name`: Name of the release to update

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--version`: Version ID to point the release to
- `--server-config-id`: Server config ID to use
- `--runtime-config-id`: Runtime config ID to use
- `--unset-version`: Unset the version ID
- `--unset-server-config-id`: Unset the server config ID
- `--env`: Environment to update (Series-internal)

> **Note:** `rundot game update-tag` is retained as a backwards-compatible alias.

### game delete-release

Deletes a specific release for your game.

```bash
rundot game delete-release <release-name>
```

**Arguments:**

- `release-name`: Name of the release to delete

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to delete from (Series-internal)

> **Note:** `rundot game delete-tag` is retained as a backwards-compatible alias.

### game copy-release

Copies a release configuration to another release.

```bash
rundot game copy-release <source> <target>
```

**Arguments:**

- `source`: The source release to copy from
- `target`: The target release to copy to

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to use (Series-internal)

> **Note:** `rundot game copy-tag` is retained as a backwards-compatible alias.

### game list-editors

Lists the editors of your game.

```bash
rundot game list-editors
```

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to use (Series-internal)

### game add-editors

Add people who can edit your game.

```bash
rundot game add-editors <emails>
```

**Arguments:**

- `emails`: Email addresses of the editors to add (space-separated)

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to update (Series-internal)

### game remove-editors

Remove people who can edit your game.

```bash
rundot game remove-editors <emails>
```

**Arguments:**

- `emails`: Email addresses of the editors to remove (space-separated)

**Options:**

- `--game-id`: The game ID (reads from `game.config.prod.json` if not provided)
- `--env`: Environment to update (Series-internal)

### game api-keys

Manage per-game API keys (`rk_` deploy keys) used for headless CI/CD auth with
`rundot login --api-key`. Key management requires an interactive owner login — it is
intentionally blocked when you are authenticated with an `rk_` key.

```bash
rundot game api-keys create --label "GitHub Actions" --expires-in-days 90
rundot game api-keys list
rundot game api-keys regenerate --key-id <KEY_ID>
rundot game api-keys revoke --key-id <KEY_ID>
```

**Subcommands:**

- `create`: Create a **deploy** key (`rk_<gameId>_<hex>`). Prints the secret **once** — save it immediately.
  - `--label`: Human-readable label
  - `--expires-in-days`: Days until expiry (1–365, default 365)
- `list`: List keys with id, label, type (deploy/playground), status (active/expired/revoked), and dates.
- `regenerate`: Revoke a key and issue a replacement secret **of the same type** in one step.
  - `--key-id` (required), `--yes` to skip confirmation
- `revoke`: Revoke a key immediately.
  - `--key-id` (required), `--yes` to skip confirmation

All subcommands accept `--game-id` (reads from `game.config.prod.json` if omitted) and `--env` (Series-internal).

#### Two key types: `rk_` (deploy) vs `pk_` (playground)

Keys are **prefix-typed** — the type is intrinsic to the key, not a setting:

- **`rk_` (deploy/CI)** — deploy, marketing, content-gen capable. Minted by
  `api-keys create`. Lives in `RUNDOT_API_KEY`.
- **`pk_` (playground)** — a low-blast-radius credential that can **only** open a
  headless playground-login session; rejected by every deploy/marketing/spend route,
  and the playground sign-in endpoint accepts only `pk_` keys. Minted by
  [`rundot playground grant-access`](#playground); lives in `RUNDOT_PLAYGROUND_KEY`.

A leaked `pk_` key can only create a wipeable playground session — it cannot spend
money or ship a build. Use it (never an `rk_` deploy key) for the headless dev-server
on-ramp.

### playground

The headless dev-server on-ramp. `grant-access` mints a **playground key** (a
`pk_…` key, label `headless-dev`, **365-day CLI default**) for the current game
and writes it to `.env.local` as `RUNDOT_PLAYGROUND_KEY=<secret>`. The SDK
playground plugin reads that key from `.env.local` so `npm run dev` signs in
headlessly with no `vite.config` editing. The key never leaves your dev server.
(It must run against the prod environment — playground sign-in is prod-federated.)

```bash
rundot playground grant-access                        # mint (365-day default) + write .env.local
rundot playground grant-access --expires-in-days 14   # shorter TTL (1–365)
rundot playground revoke-access                       # revoke server-side + strip the line
```

Options:

- `--expires-in-days`: Days until the key expires (1–365, **default 365**). Same
  range and default as `game api-keys create` — so CI secrets and local-dev keys
  both last a year without a re-mint unless you pass a shorter value.
- `--force`: Allow writing into a git-tracked `.env.local` (otherwise refused).

This writes a **durable secret to disk** — it is for deliberate headless use. The
default interactive Google sign-in in the dev toolbar needs no key at all; prefer
it when you can. `grant-access` refuses to write into a git-tracked `.env.local`
(use `--force` to override) and refuses to persist anything the server didn't hand
back as a `pk_` key (so a deploy-capable key never lands in the playground slot).

`revoke-access` reads the key from `.env.local` (refusing if it isn't a `pk_`
key), revokes it by the keyId recorded at grant time (falling back to an
unambiguous prefix match via `api-keys list`), then removes the line. The raw
secret can't be revoked directly — only hashed secrets are stored. A subsequent
`npm run dev` falls back to the toolbar Google sign-in.

Both subcommands accept `--game-id` (reads from `game.config.prod.json` if omitted) and `--env` (Series-internal).

Marketing commands read from the nearest project `rundot/` folder, or the legacy
`.rundot/` folder. `marketing prepare` always creates `rundot/marketing/` at the project
root or nearest Git root. You can run them from the repository root or from a folder
inside that project tree. Outside a Git repository, it uses the current directory.
It does not create a second campaign tree below an existing `rundot/` folder.

### Creator analytics exports

Run `rundot analytics queries` to see which exports accept dates. The start date is inclusive. The end date is exclusive. Use UTC dates in `YYYY-MM-DD` form and a range of up to 90 days. The end date can be no later than the current UTC date. With only `--since`, the export ends at the start of the current UTC date. With only `--until`, the export uses the query's usual 7- or 30-day lookback before that date.

For `crash_sessions_7d`, `error_breakdown_7d`, `error_signatures_7d`, and `platform_job_health_7d`, the start date must be on or after the current UTC date minus seven days. This limit also applies to the start date calculated from `--until` alone. The API returns HTTP 400 if the start date is too early.

```bash
rundot analytics export funnel_steps_30d --game-id <id> --since 2026-11-13 --until 2026-11-20 --output funnel.csv
```

Funnel counts and conversion are calculated separately for each platform and game build. Each observed step name has its own row. The conversion denominator counts distinct sessions across all names at the previous step number in the same group.

`custom_event_metrics_30d` provides `unique_players` per event, platform, and build. Use one value per group. Rows with `row_kind=event` report event occurrences. Rows with `row_kind=parameter` report numeric samples and appear first.

### Marketing budget and supplied art

Marketing budgets accept whole credits only. 1,000 credits = $1 USD.
Use digits without commas or currency signs. Values must be multiples of
10 credits. Decimal dollar inputs return a credit-specific error.

    rundot marketing prepare --name launch --platforms android --budget 50000 --days 14
    rundot marketing prepare --name ongoing-launch --platforms android --ongoing --daily-budget 50000
    rundot marketing budget --name launch --credits 100000

The CLI converts credits to integer cents for the server. `--target-cpi` remains
a separate USD bid target. The internal restore command uses `--budget` in
credits. `--budget-cents` returns a migration error instead of changing units.

`prepare --override` keeps saved prompts and briefs. Explicit per-kind prompt
flags replace the corresponding text. Metadata changes print a warning to
review saved text. Store and video briefs remain saved when their use is disabled.

`marketing submit` accepts supplied art when the selected files pass all submit
checks. Unfilled generation instructions produce a warning. The required prompt
fields remain in the server moderation and review record. `marketing generate`
still blocks unfilled instructions.

### AppLovin creator beta

Set `RUNDOT_BETA_FEATURES=1` and use a server where AppLovin is enabled.
Choose one app platform, a total budget in credits, a flight of 1 to 30 days,
and a target cost per install in USD.

```bash
export RUNDOT_BETA_FEATURES=1
rundot marketing prepare --name app-launch --network applovin --game-id GAME_ID \
  --platforms android --budget 100000 --days 5 --target-cpi 1.25 --countries US
rundot marketing generate --name app-launch
rundot marketing preview --name app-launch
rundot marketing submit --name app-launch
rundot marketing status --name app-launch
rundot marketing stats --name app-launch
```

Fill the creative briefs before generation, or supply the files in the campaign
directory. Select one square image for review, 1 to 10 images in `vertical/`,
and 1 to 10 portrait MP4 files in `video/`. Submit sends the campaign for UA
approval. Use `status` to check approval and the fixed UTC flight window.
Use the standard `pause`, `resume`, and `cancel` commands to control the campaign.
A pause keeps the original end date. Use a new campaign for a different budget
or flight window. RUN staff can pass `--platform-funded` at `prepare` to fund an
AppLovin beta campaign on RUN money.

For a D7 or D28 ROAS campaign, add `--applovin-optimization d28-roas` and
`--target-roas 100` at `prepare`, and omit `--target-cpi`. The target is a
percent from 1 to 9999, so 200 means 2x. Use at least 5 countries and a
flight of 14 to 30 days. Give each entry in `creativeFamilies` one
`verticalPath` and one `videoPath`. Each family then ships as its own
creative set, and a ROAS launch needs at least 10 sets (at most 20). Run `preview` to see
the sets, then `submit --dry-run` to check the full request with no upload.
The server account policy must list the ROAS day, or submit fails before any
upload. See `docs/applovin-ads-pilot-runbook.md` for the current Ads Manager
goal blocker before you try a live D28 proof.

### AppLovin pilots for RUN operators

Use an interactive RUN admin login and set `RUNDOT_BETA_FEATURES=1`.
Prepare one OS per pilot. Use the approved Ads Manager media IDs and the
default app store page. Repeat `--existing-asset` for each asset. Set the
start to midnight UTC so the budget days match the report days.

```bash
rundot marketing prepare --name pilot --network applovin --game-id GAME_ID \
  --platforms android --platform-funded --daily-budget 10000 --days 2 \
  --starts-at-utc 2026-12-15T00:00:00Z --countries US --goal revenue \
  --target-cpa 3.00 --existing-asset MEDIA_ID
rundot marketing preview --name pilot
rundot marketing submit --name pilot
rundot marketing status --name pilot
```

For a game share payload, add `--share-params '{"levelId":"boss-42"}'` or
`--share-params-file payload.json` to `prepare`. The payload must be a JSON
object with string values. Use `preview --json` to review it before submit.

Submit registers a pilot for manual draft creation. Review the approved
media, targeting, dates, tracking links, and moderation in Ads Manager.
Record the saved draft URL and the attached creative set ID with
`marketing record --event draft-saved`. Use `record --help` for the other
manual actions. UA records launch approval after the server reports that the
required proofs are available. Launch and stop the pilot in Ads Manager.
The $50 pilot spend ceiling applies across all approved flights.

Use `marketing record --event report --report-file FILE --evidence RECEIPT`
to import the Ads Manager UTC daily campaign CSV. Use `marketing stats --name
pilot` to read spend and the vendor delivery metrics from that snapshot.
The CLI labels RUN cohort metrics unknown when no verified readout is
available. For `status`, `stats`, and `record`, pass `--network applovin` if
the campaign manifest is outside your current project.

### PropellerAds creator beta

Use `RUNDOT_BETA_FEATURES=1` with any game that you can edit.
This beta serves Android phones in the US through in-page push.
Use a fixed web campaign with a lifetime budget of at least 10,000 credits
($10 USD).
RUN marketing operators can add `--platform-funded` to `prepare`. Then RUN pays
for the campaign, and no credits are used.

```bash
export RUNDOT_BETA_FEATURES=1
rundot marketing prepare --name push-test --network propellerads --platforms web --budget 10000 --days 1
rundot marketing generate --name push-test --kind push-icon
rundot marketing preview --name push-test
rundot marketing submit --name push-test --dry-run
```

Read the dry-run output before you submit. The dry run runs the submit checks
(creative sizes, copy lengths, budget, segment, and CPC), prints the request,
and uploads nothing. When the output is correct, submit the campaign:

```bash
rundot marketing submit --name push-test
rundot marketing status --name push-test
rundot marketing stats --name push-test
```

Supply one 192×192 PNG in `push-icon/`. An optional 360×240 PNG goes in
`push-image/`. Edit `headlines` and `primaryTexts` in `campaign.json` to supply one
headline of up to 30 characters and one primary text of up to 40 characters.
Fill the creative briefs before using `generate`. The push-icon brief asks for
one motif and no text, because the headline names the game. The push-image brief
asks for one bold subject at 3:2. Submit sends the draft for
review. Flight and resume require provider readiness, a game page that loads,
and valid tracking configuration. `marketing stats` shows qualified web play.
Same-game D1 and D7 remain provisional after the return day closes until the
source proves coverage.
Cost per 60-second player uses settled spend after the play window closes.
`marketing status` shows why a refund is pending.

### Meta asset limits and Dynamic Creative

Meta Dynamic Creative (placement delivery or any web leg) enforces a combined
limit of 10 images and videos. In asset-pool mode without a web leg, app-only
campaigns allow up to 30 images and 10 separate videos. Google campaigns allow up
to 20 source images (square + vertical + landscape); each ad uses 20 of their
landscape, square and portrait versions. Google `purchase` campaigns, and platform-funded
Google install campaigns with an app leg, also generate and ship six videos (two each in 16:9, 9:16 and 1:1), uploaded to YouTube at submit. When `campaign.json` has no ad copy,
`marketing generate` has RUN's ad copywriter write five distinct headlines and
primary texts; `--refresh-copy` replaces existing copy. See [Marketing Creative Best Practices](venus_cli/Assets/Marketing/prepare-help.md) for full delivery rules and family planning.

### Campaign types (optimization intent)

Pass `--campaign-type` to select what ad networks optimize delivery toward:
- `traffic-install` (default): Optimizes for link clicks on web, app installs on mobile.
- `engaged-play`: Optimizes for players who reach 30 seconds of active gameplay or beat level 1. Recommended for entry-level creator budgets (minimum ~15,000 credits/day / $15/day).
- `tutorial-complete`: Optimizes for players who finish the game's tutorial. The game reports it with `trackFunnelStep(1, 'tutorial_complete', 'onboarding')` or `recordCustomEvent('tutorial_complete')`; mobile-web (`/mini`) legs only (minimum ~25,000 credits/day / $25/day).
- `signup`: Optimizes for verified email capture or confirmed user account creation (recommended minimum ~50,000 credits/day / $50/day).
- `purchase`: Optimizes for paying players via server-side Conversions API (CAPI).
- `value`: Optimizes for higher-value purchasing players (ROAS-based).

Example:

    rundot marketing prepare --name launch-engaged --platforms web --web-devices mobile --campaign-type engaged-play --budget 280000 --days 14

### Web destinations and conversion experiments

Web legs can route either to the lightweight mini player (`/mini/{gameId}`) or to the canonical game page (`/{username}/{slug}`).

- `--destination mini|canonical`: Choose the web destination. `mini` runs the lightweight in-app playable with milestone tracking and end-of-play conversion exits. `canonical` routes directly to the clean game page URL (without `cv` query parameters).
- `--conversion-experiment auto|a2hs|standalone|app|email|rcs`: Playable conversion exit attached to `/mini` URLs (`email` or `rcs` required for `signup` campaigns; `rcs` is US-only).
- `--landing-url <url>`: Optional explicit custom landing page URL override (takes precedence in deciding destination).

Campaign types `tutorial-complete` and `signup` require `--destination mini`. `engaged-play` defaults to `mini` and also accepts `--destination canonical` on any device. On `--network google`, `engaged-play` runs web legs only on the canonical game page: an unset destination resolves to `canonical`, `mini` is rejected, and bidding is `maximize-conversions` on the engaged-play conversion (the game page uploads it to Google Ads for a Google click). The server must have `GOOGLE_ADS_WEB_ENGAGED_PLAY_CONVERSION_ACTION` and `GOOGLE_ADS_WEB_ENGAGED_PLAY_CUSTOM_GOAL` set. Mini destination cannot be paired with desktop device targeting.

### Reading campaign revenue

`rundot marketing stats --name <campaign>` reports game revenue for the
promoted game. This amount matches creator-dashboard revenue before the creator
share. It includes paid Buck spend in that game, less refunds, and finalized
game ad revenue. It excludes wallet purchases until the value is spent in the
game. Provider conversion value is a diagnostic. It is not game revenue. Ad
revenue can lag through the last finalized UTC day shown by the command.

### Retention reporting

`rundot marketing stats --name <campaign>` reports rolling retention separately from legacy calendar retention.
Rolling retention measures user return activity in an exact 24-hour interval after the attributed first session (such as 24–48 hours for D1).
The calculation requires 10 seconds of observed session duration.
The command displays four explicit states: measured (`returned/eligible`), pending, unavailable, or error.
Measured values include the source warehouse snapshot identifier.
Legacy calendar retention displays to-date return rates without exact rolling intervals.

### Campaign app deep links

Meta iOS and Android app legs use the game id and selected tag to build a
server-side `run.game://app` deferred target. Meta receives that value in its
deep-link field and receives the HTTPS app-store URL separately. Do not add a
deep-link string to `campaign.json`. Unity and Google use separate provider
paths. See [the deferred deep-link specification](../docs/marketing-deep-links.md).

`rundot marketing preview` resolves your campaign against the server and reports
one line per leg. Every valid leg has one destination — your game — and if a
campaign cannot open your game (for example, the game has no working OneLink or
a Google app campaign targets an unpublished tag), the server refuses it with
the reason:

    google:android: the ad points at your game.

| Line | What it means |
|---|---|
| `the ad points at your game.` | Ready. A native leg is set up for the game; the platform resolves the route after install. |
| `the ad opens your game in a browser.` | Ready. A web leg lands on the game page. |

The preview never prints RUN's Google Ads account, the internal carrier URI, the provider
attribution tags, or provider error text. Those are RUN internals; the server withholds
them for creators and only a platform operator sees them. See
[the deferred deep-link specification](../docs/marketing-deep-links.md).

### Store pages (custom store listings and custom product pages)

`rundot marketing store` manages a game's Google Play custom store listing
(`--store google`) and App Store custom product page (`--store apple`).
`prepare` creates `rundot/store-listing/<store>/store-listing.json` and image
folders, `submit` uploads them for RUN.game review, `status` shows both stores,
`pull` downloads the server package, and the game owner runs `enable` or
`disable`. `submit`, `prepare` and `status` print the review disclaimer. Signed
upload URLs are never printed. Admin commands are hidden: `list`, `approve`,
`reject`, `cancel`, `send`, `reset-to-manual`, `mark-in-store-review`, `mark-live`,
`mark-store-rejected`, `retire`, `export`, `inventory`. With App Store
automation on (`inventory --store apple --automation on`, production only),
`send --store apple --version <v>` submits an approved page to App Store
review and a server sync records Apple's result. With the Play Console worker
on (`inventory --store google --automation on`, production only),
`send --store google --version <v>` queues the listing for the worker; after
Google approves, an admin runs `mark-live`. `inventory --store google
--release-hold on|off` pauses new worker jobs around an Android release.
`reset-to-manual --store google` clears a stopped worker job after an admin
checks Play Console, and `retire --confirm-deleted --delete-in-play-console`
lets the worker delete the listing before the slot is released. `retire --revert-active`
moves active referencing Meta campaigns off the page first.

To move an existing live, paused, or pending-review Meta Android or iOS campaign
onto or off a Play CSL or App Store CPP in place (same campaign and ad set,
spend and insights preserved; Meta resets ad-set learning):

```bash
rundot marketing update-store-page --name <campaign> --csl auto --dry-run
rundot marketing update-store-page --name <campaign> --csl <slug|auto|off> [--csl-delivery placement|asset-pool]
rundot marketing update-store-page --name <campaign> --cpp <uuid|auto|off>
```

If an in-place store-page update stops part way, RUN admins clear the campaign
lock after checking Meta Ads Manager with
`rundot marketing store-page-repair --name <campaign> --clear`.

Each package can include one video. For Apple, add
`"appPreview": { "file": "videos/app-preview.mp4" }` to `store-listing.json`.
Put a portrait iPhone MP4 at that path. Use H.264, AAC stereo, and a frame size
of 886 × 1920. Keep it between 15 and 30 seconds and at or below 50 MiB.
For Play, set `"promoVideoUrl": "https://www.youtube.com/watch?v=VIDEO_ID"`
to a public or unlisted video that meets the Play preview requirements.

Leaving out the video field keeps the existing draft, pending, or live video.
To replace a video, submit the new file or URL. This release supports adding and
replacing videos. To resubmit a rejected video revision, include the file or URL.

RUN.game screens the Apple file and reviews both videos with sound. Admins
approve the exact revision in Admin. The admin CLI also accepts `--video-reviewed`
after the reviewer watches the video. For Apple, an operator downloads the
approved MP4 from Admin and adds it in App Store Connect. Play sends with a video
stay manual until the operator enables `inventory --store google --video-send on`
after the required Play Console check. See the
[store listing runbook](../docs/store-listing-automation-runbook.md).

For Google Play, pass `--ai-assets all` or `--ai-assets none` to declare the same
answer for all images at submit. For a mixed package, add an entry such as
`{"file":"images/play-phone/01.png","aiGeneratedOrEdited":true}` to `images`
in `store-listing.json` for each file. Use `false` for an image made without AI.
When you replace a pulled image, update or remove its recorded `sha256` and
declare that image again. Listings with missing answers use the manual Play
Console step.

`marketing prepare --network meta` inherits a live, enabled store page into
`campaign.json` (`storePageSource`). `--network google` inherits the Play listing
on a campaign with an Android leg; the operator attaches it in Google Ads by hand
before flight. `--csl off` / `--cpp off` opt the campaign out (`storePageOptOut`).

## Apple Ads marketing (beta)

Apple Ads (`--network apple`, behind `RUNDOT_BETA_FEATURES=1`) creates iOS Search
Results (`APPSTORE_SEARCH_RESULTS`) campaigns using Search Match
(`automatedKeywordsOptIn: true`) and your game's owned, managed, live App Store
Custom Product Page (`--cpp <uuid>`, or inherited automatically from the game's
live Apple CPP). No generated ad images or videos are required:

    RUNDOT_BETA_FEATURES=1 rundot marketing prepare --name launch-asa --network apple --budget 100000 --days 7
    RUNDOT_BETA_FEATURES=1 rundot marketing preview --name launch-asa
    RUNDOT_BETA_FEATURES=1 rundot marketing submit --name launch-asa

`prepare` defaults `--platforms` to `ios`, inherits the game's live Apple CPP, and
skips creative prompts. `preview` prints the CPP and App Store destination summary.
`submit` requires a published `public` game tag and an owned, managed, live Apple CPP.

## Unity Ads marketing

Unity is available when enabled. Create separate paused campaigns for iOS and
Android:

    rundot marketing prepare --name launch-ios --network unity --platforms ios --target-cpi 3.00 --budget 500000

Unity defaults to `--creative-format video`, which requires one square creative and one MP4. Pass `--creative-format playable` (single-file HTML playable, 0 square images, 0 video) or `--creative-format video+playable` (1 MP4 + 1 HTML playable, 0 square images) to ship Unity playables. `marketing generate` creates the MP4 from the prepared video brief (when required) and compiles the playable via `npx vite build --mode playable-unity`.
Submit creates a paused campaign and waits for creative approval before it can be
launched. Use `rundot marketing status` to see the provider, platform, campaign ID, and readiness.
For Unity and Reddit, it also shows the saved Flight approval, network review, and delivery.
When the provider reports impressions or spend, the command shows the observation date.

### Playable ads (Google, Meta, Unity)

Add an interactive playable ad to a Google or Meta app campaign with `--with-playable` (or `--creative-format playable|video+playable` on Unity) and optional `--playable-orientation responsive|portrait|landscape`. Playables are supported on app legs (`android`, `ios`) only; `web` legs and Meta `--budget-mode abo` are refused.

- For an SDK build, run `marketing generate --name <name> --kind playable`. It runs `npx vite build --mode playable-<network>` and copies the output into `rundot/marketing/<name>/playable/0.html` for Meta or Unity, or `playable/0.zip` for Google. The SDK checks the result for the target network bridge and CTA. The build uses zero paid AI generations for the playable.
- For a prebuilt artifact, use `marketing prepare --platform-funded --playable <file>` with the campaign options. Prepare stages the file in the same folder. Add the required companion assets and finish the copy in `campaign.json`.
- The Meta HTML limit is 2,000,000 bytes. The Unity HTML and Google ZIP limits are 5,000,000 bytes each. Google also limits the ZIP to 512 files and 25,000,000 inflated bytes.
- Meta needs asset-pool delivery, CBO, a selected square feed image, and exactly one selected MP4 such as `video/0.mp4`. Supply at least one headline and one primary text. Give either field a second distinct option.
- Run `marketing preview --name <name> --check` for local package and campaign checks. Use `marketing preview --playable <file> --network <network> --check` for a standalone package. Check runs offline and uses the bundled Cloud Run validator when Node is available. If Node is unavailable, the CLI reports the limit and checks the local package. The browser preview can show a valid playable while you fix campaign errors. Submit displays the deployed Cloud Run result before it requests provider creation.
- `marketing preview --name <name>` opens a local simulator. To inspect one file, use `marketing preview --playable <file> --network <network>`. It simulates Google `ExitApi`, Meta `FbPlayableAd`, or Unity MRAID with offline CSP restrictions. Press Ctrl+C to stop. The provider WebView remains unverified.
- `marketing submit` creates a PAUSED campaign at the selected ad network queued for UA review in Slack and Admin (where reviewers can inspect the playable, simulated CTA, and provider asset ID before flighting).

## Analytics request limits

The analytics commands are generally available.

Each account can make 30 `rundot analytics export` requests per 60-second window across its games.

SQL-backed exports share four admission slots per warehouse. If all four are in use, the service returns `429 EXPORT_BUSY` with a `Retry-After` header before it submits a query. The CLI shows the suggested delay. The service uses a 120-second export deadline and returns `504 EXPORT_DEADLINE_EXCEEDED` when that deadline expires. The CLI sends one request and displays the error. Start a new command when you want to retry.
`rundot analytics queries` has a separate limit of 10 requests per 60-second window.
Run exports in sequence. If HTTP 429 includes `Retry after N seconds.`, wait that long and
run the failed command again. If the CLI shows no delay, stop the batch and try again later.

## Store Page Commands

Manage your game's store page: name, description, cover and up to 8 screenshots. Edits go to one draft
per game on the server, shared with Studio's Store page panel. Nothing reaches players until you submit:
name and description then go live at once, and screenshots go to review (straight to live on a game that
isn't public). The cover is a project file that ships with your next `rundot deploy` (after a build, in a
project with a build step).

Every command takes `--game-id` (read from `game.config.<env>.json` when omitted) and `--json`.

| Command | What it does |
|---|---|
| `rundot store-page status` | Live page, unsubmitted changes, review state and reviewer message, library use (n/30), local cover |
| `rundot store-page set [--name <s>] [--description <s> \| --description-file <path>] [--cover <jpg>]` | Name and description go to the draft; `--cover` checks a 512x512 JPEG (at most 1 MB) and writes it to `public/thumbnail.jpg` (`thumbnail.jpg` in a project without `package.json`), removing the other cover files |
| `rundot store-page screenshots add <file...> [--at <n>] [--caption <s>]` | Upload PNG, JPEG or WebP images (20 MB each) in parallel; the ones that pass moderation join the draft in order from position `--at`. `--caption` applies to every image |
| `rundot store-page screenshots remove <ref>` | Remove a screenshot from the draft (the image stays in the library) |
| `rundot store-page screenshots move <ref> --to <n>` | Move a screenshot to position `n` |
| `rundot store-page screenshots caption <ref> [<text> \| --clear]` | Set or clear a caption |
| `rundot store-page diff` | The draft against the live page: added, removed, moved and recaptioned screenshots |
| `rundot store-page submit [--yes]` | Show the diff, confirm, submit |
| `rundot store-page discard [--yes]` | Show the diff, confirm, throw the draft away |
| `rundot store-page withdraw [--yes]` | Withdraw the screenshots waiting for review |
| `rundot store-page library list` | The image library and where each image is used |
| `rundot store-page library prune [--yes]` | Delete images not on the live page, in review or in the draft |

`<ref>` is `#n` or `n` (1-based position in the draft's screenshot list) or a media ID. Quote `#n` in a
shell, where `#` starts a comment.

`submit` and `discard` act only on the changes they showed. If the draft changes in the meantime they show
the new diff and ask again; with `--yes` they exit 1. Without a terminal, or with `--json`, `submit`, `discard`,
`withdraw` and `library prune` need `--yes`.

```bash
rundot store-page set --name "Star Hopper" --description-file description.txt
rundot store-page screenshots add shots/*.png
rundot store-page diff
rundot store-page submit
```

## Generate Commands

AI asset-generation commands live under the `generate` subcommand: images, audio
(music, SFX, text-to-speech), and video. These let you produce game-ready
assets from text prompts (and optional reference media) directly from the terminal.

```bash
rundot generate <kind> [options]
```

> **Note:** `generate` and its subcommands are now generally available and appear
> in `rundot --help`. The `marketing` command group is also generally available for
> Meta Android campaigns (other networks and platforms remain beta-gated). A few other
> command groups remain beta-gated — hidden until you set `RUNDOT_BETA_FEATURES=1`
> (or `true`) in your environment: `stats`, `collectibles`, `entitlements`, and the `image`
> utility group (`image depth` / `remove-bg` / `upscale` / `turnaround`). The `image`
> utilities are also prod-only and require an interactive `rundot login` (they
> reject `rk_` API-key sessions).

### Behavior shared by all generate commands

- **Auth required.** Run `rundot login` first. Generation runs against the active
  environment's venus-server; if that environment has no generation endpoint
  configured, switch with `rundot set-env <prod|staging|dev|local>`.
- **Game ID is optional.** When omitted, `--game-id` is read from
  `game.config.<command-env>.json` in the current directory. For `generate`,
  `marketing`, and `socials` that env is the active env (`rundot set-env`).
  For `game generate-thumbnail` it is `--env` (prod only). When that env is
  prod, the file is `game.config.prod.json`. A config that names a `gameId`
  is enough — deploy-only fields such as `relativePathToDistFolder` are not
  required. **Credit-spending commands also work with no game ID at all** —
  the generation is then billed to the authenticated creator. That covers
  `text`, `image`, `music`, `sfx`, `tts`, `video`,
  `design-voice`, `save-voice`, `list-voices`,
  `estimate`, the `image` utilities (`depth`, `remove-bg`, `upscale`,
  `turnaround`, `edit`), and the 3D commands (`3d`, `remesh-3d`, `retopo-3d`,
  `rig-3d`, `animate-3d`). The older `game generate-3d` / `remesh-3d` /
  `rig-3d` / `animate-3d` forms keep working as aliases with the same options.

  Two command families stay game-scoped by nature: `game generate-thumbnail`
  (it *is* a game's thumbnail) and the `marketing` / `socials` commands
  (campaigns and launch packets belong to a game). In a game directory they
  still read the config `gameId`. Pass `--game-id` only to override, or when
  you are not in a game directory.
- **File-key inputs read from one partition.** Options that take a *file key*
  (`--image-file-key`, `--model-file-key`, a bare key passed to a reference
  flag) resolve through creator storage: the named game's storage, or your
  own creator storage when there is no game. A key written under one partition
  does not resolve under the other. The dedicated sprite flags are the
  exception: `--reference-file`, `--reference-file-key`, `--edit-file`, and
  `--edit-file-key` on `generate sprite` name game-scoped SpriteCook assets
  and still need a game; without one, use the SpriteCook asset-id inputs.
  Sprite `--source-url` follows the general rule.
- **Where gameless assets live.** Gameless generations are stored under a
  per-creator partition rather than a game's, and their background jobs are
  polled/drained there too. List and remove them with [`rundot assets`](#assets) — same `--game-id`
  resolution, so the command run in a game directory operates on that game.
- **Generated assets count against your storage quota.** Every generated image,
  audio clip, and 3D model is stored in RUN's bucket and counted against
  your creator storage cap — which is **global across all your games**, not
  per-game. Over the cap, generation is refused with a `429`. Free space with
  `rundot assets rm`; see what is using it with `rundot assets list`.
- **Server compatibility.** Gameless generation requires a venus-server that
  recognizes creator-direct billing on the target route. **Deploy the Cloud Run
  changes before distributing a CLI that emits gameless requests** — an older
  backend rejects them with `Game ID is required for this endpoint`.
- **Output file.** The result is downloaded to `--out` if provided; otherwise a file
  name is derived from the prompt (e.g. `a-brave-knight.png`). Parent directories are
  created as needed.
- **Sidecar metadata.** A `<output>.json` sidecar is written next to each generated
  asset, recording the generation ID, prompt, model/provider, and other metadata.
- **`--json`.** Every command supports `--json` for machine-readable output (useful
  for scripting and agents).
- **Credit-usage reporting.** On success, the image, audio (music/SFX/TTS), and video
  commands print the credits charged for the call and your remaining
  balance — e.g. `Used 800 credits · 47,200 remaining`. The remaining figure is
  omitted (`Used 800 credits`) when the balance can't be read. Under `--json`,
  the same data is on a `credits: { used, remaining }` object. See
  `rundot credits` for aggregate spend history and `rundot intel balance` for a
  standalone balance.

### generate estimate

Get an unbilled credit quote before generating. Pass the generation kind followed
by the options that affect its price:

```bash
rundot generate estimate image --model gemini-3-pro-image-preview --image-size 4K
rundot generate estimate music --duration 60
rundot generate estimate text --model claude-sonnet-4-6 --messages-file ./messages.json --max-tokens 2000
rundot generate estimate model3D --provider hunyuan3d-v3.1-pro --mode text-to-3d
rundot generate estimate animate-model3D --animations idle,walk
rundot generate estimate upscale --content-type image/png --resolution 1080p
```

Fixed RUN-priced operations are labeled `exact at current pricing`. Variable-cost
operations print the likely estimate, a low–high credit range, the percentage
below/above the estimate, and why the final charge can vary. Use `--json` for the
same structured fields (`credits`, `lowCredits`, `highCredits`,
`lowerPercent`, `upperPercent`, `exact`, and `reason`). The command never runs a
model or debits credits.

For text generation, the CLI sends `--messages-file`, `--system`, and the output
token cap to the server. The server applies the same prompt-token estimator and
model pricing used by real generation preflight; the CLI contains no pricing or
token-estimation logic.

### generate image

Generate an image from a text prompt, with optional reference images and background
removal. Output defaults to `<prompt-slug>.png`.

```bash
rundot generate image --prompt "A brave knight in golden armor, fantasy game art"
```

**Options:**

- `--prompt` (required): Text prompt for image generation.
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--out`: Output file path.
- `--aspect-ratio`: Aspect ratio (e.g. `16:9`, `1:1`).
- `--model`: Model to use for generation (list ids with `rundot generate image-models`; default: the server's default model).
- `--image-size`: Native output resolution `1K`, `2K`, or `4K` (only some models support it; the server's error names them).
- `--background`: Native background mode `auto`, `transparent`, or `opaque` (only some models support it; the server's error names them).
- `--custom-param`: Pass an allowlisted model-specific parameter as `key=value` (repeatable, alias `--provider-option`; e.g. `--custom-param background=transparent`).
- `--negative-prompt`: Negative guidance text (max 1000 chars).
- `--seed`: Reproducibility seed.
- `--reference-image`: Reference image — local file path, HTTPS URL, data URI, or creator-storage key. Repeat up to 10 times. Local files are uploaded automatically.
- `--remove-background`: Remove background from the generated image (uses model defaults; pair with the `--remove-background-*` options to tune).
- `--remove-background-model`: `bria` (fast) or `birefnet` (high quality). Default: `bria`.
- `--remove-background-variant`: BiRefNet variant `light`, `heavy`, or `portrait` (only with `--remove-background-model birefnet`).
- `--remove-background-resolution`: BiRefNet resolution `1024x1024` or `2048x2048` (only with `--remove-background-model birefnet`).
- `--json`: Machine-readable JSON output.
- `--max-credits`: Maximum credits allowed for generation (non-negative safe integer).

### generate music

Generate music from a text prompt. Output defaults to `<prompt-slug>.mp3`.

```bash
rundot generate music --prompt "Upbeat 8-bit chiptune boss theme" --duration 30
```

**Options:**

- `--prompt` (required): Text prompt for music generation.
- `--duration` (required): Duration in seconds (3–300).
- `--provider`: Audio provider (default: `elevenlabs`).
- `--model`: Model used by the selected audio provider. If omitted, the provider selects its default model.
- `--client-ref`: Opaque correlation ID echoed back in job events.
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--out`: Output file path.
- `--json`: Machine-readable JSON output.

### generate sfx

Generate a sound effect. Output defaults to `<description-slug>.mp3`.

```bash
rundot generate sfx --description "Glass shattering on stone, sharp and bright" --duration 2
```

**Options:**

- `--description`: Description of the sound effect (materials, intensity, context). Either `--description` or `--prompt` is required.
- `--prompt`: **Deprecated** — use `--description`. If both are given, `--description` wins and `--prompt` is ignored.
- `--duration`: Duration in seconds (0.5–30).
- `--provider`: Audio provider (default: `elevenlabs`).
- `--client-ref`: Opaque correlation ID echoed back in job events.
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--out`: Output file path.
- `--json`: Machine-readable JSON output.

### generate video

Generate a video from a text prompt. Supports text-to-video, image-to-video, and
reference-to-video across multiple providers. Output defaults to `<prompt-slug>.mp4`.
Executes via asynchronous background job polling with up to a 35-minute completion
window, supporting long-running and high-resolution models without HTTP gateway timeouts.
If cancelled via Ctrl+C, the job is cleanly cancelled upstream.

```bash
# Standard generation
rundot generate video --prompt "A spaceship flying through an asteroid field" \
  --provider seedance-2.0 --duration 6 --resolution 720p

# Studio workflow with spend cap and idempotency
rundot generate video --prompt "A spaceship flying through an asteroid field" \
  --max-credits 500 --idempotency-key "op-1234" --client-ref "flow-5678" --json

# Resume missing download or pending job
rundot generate video --out "asteroid-flight.mp4" --resume --json
```

**Options:**

- `--prompt`: Text prompt for video generation. Required for new generations.
- `--provider`: AI provider/model identifier (defaults to `seedance-2.0`). Run `rundot generate video-models` to list all available models and their supported modes.
- `--mode`: `text-to-video`, `image-to-video`, or `reference-to-video`. Default: `text-to-video`.
- `--duration`: Duration in seconds (per-model bounds; see `generate video-models`).
- `--seed`: Reproducibility seed.
- `--negative-prompt`: Negative guidance text (when supported).
- `--aspect-ratio`: e.g. `16:9`, `9:16`, `21:9`, `4:3`, `1:1`.
- `--resolution`: e.g. `480p`, `720p`, `1080p`.
- `--generate-audio`: Generate accompanying audio.
- `--camera-fixed`: Fix the camera position (when supported).
- `--cfg-scale`: Classifier-free guidance scale (when supported).
- `--shot-type`: `customize` or `intelligent` (when supported).
- `--start-image-url`: Starting frame image URL (HTTPS). **Required** for `--mode image-to-video`.
- `--end-image-url`: Ending frame image URL (HTTPS).
- `--image-reference`: Style/content reference image (HTTPS URL; reference-to-video).
- `--video-reference`: Motion reference video (HTTPS URL; reference-to-video).
- `--audio-reference`: Voice-cloning audio reference (HTTPS URL).
- `--multi-prompt`: Multi-prompt segment in the form `prompt=<text>,duration=<seconds>`. Repeat for multiple segments.
- `--client-ref`: Opaque correlation ID echoed back in job events and receipt.
- `--request-origin`: Origin tag for analytics/audit.
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--max-credits`: Maximum credits allowed for generation (non-negative safe integer).
- `--idempotency-key`: Client idempotency key for video generation.
- `--resume`: Resume missing video download or poll pending job from sidecar without re-submitting.
- `--out`: Output file path.
- `--json`: Machine-readable JSON output.

**Studio workflow and receipts:**

When `--max-credits` is provided:
1. The CLI verifies that output files and sidecars do not conflict.
2. The CLI creates an atomic pending intent sidecar (`<output>.json`) with status `"dispatching"`.
3. The CLI submits the generation job with `draft: false`.
4. The CLI updates the sidecar with status `"pending"` and the accepted `jobId` before polling.
5. The CLI polls `GET /v1/jobs/{gameId}/{jobId}` until completed.
6. The CLI streams the video into a temporary file (max 128 MiB) and validates MP4/WebM bytes.
7. The CLI atomically moves the video to `--out` and updates `<output>.json` with status `"saved"`.

Receipt shape (`<output>.json` and `--json` stdout):
```json
{
  "schemaVersion": 1,
  "status": "saved",
  "gameId": "my-game",
  "outputPath": "public/assets/video.mp4",
  "sha256": "abcdef...",
  "byteSize": 1234567,
  "generationId": "gen-video-1",
  "jobId": "job-video-1",
  "clientRef": "op-ref",
  "maxCredits": 500,
  "request": {
    "prompt": "flying eagle",
    "provider": "seedance-2.0",
    "mode": "text-to-video",
    "durationSeconds": 5.0,
    "resolution": "720p",
    "aspectRatio": "16:9",
    "generateAudio": false,
    "draft": false,
    "idempotencyKey": "key-123"
  },
  "media": {
    "durationSeconds": 5.0,
    "width": 1280,
    "height": 720
  }
}
```

### generate video-models

List enabled video-generation models and their capabilities on the platform (tier access applies on generation).

```bash
rundot generate video-models          # tabular list with provider, mode, resolutions, duration
rundot generate video-models --json   # full machine-readable JSON catalog
```

### generate tts

Generate text-to-speech audio with a chosen voice. Output defaults to
`tts-<generationId>.mp3`.

```bash
rundot generate tts --text "Welcome, adventurer!" --voice-id <voice-id>
```

**Options:**

- `--text` (required): Text to synthesize.
- `--voice-id` (required): Voice ID to use (from `generate list-voices` or `generate save-voice`).
- `--model`: TTS model `eleven_v3` or `eleven_multilingual_v2`. Default: `eleven_v3`.
- `--provider`: Audio provider (default: `elevenlabs`).
- `--stability`: Voice stability 0–1. Lower = more expressive. Default: `0.5`.
- `--similarity-boost`: Voice similarity boost 0–1. Default: `0.8`.
- `--speed`: Speech speed 0.5–2.0. Default: `1.0`.
- `--client-ref`: Opaque correlation ID echoed back in job events.
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--out`: Output file path.
- `--json`: Machine-readable JSON output.

### generate list-voices

List the TTS voices available to your game.

```bash
rundot generate list-voices
```

**Options:**

- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--json`: Machine-readable JSON output.

**Output:** A table of `Voice ID`, `Name`, and `Category`. Use a voice ID with
`generate tts --voice-id`.

### generate design-voice

Design custom voice candidates from a text description. Returns temporary voice IDs
plus preview audio URLs; persist one with `generate save-voice`.

```bash
rundot generate design-voice --description "A warm, gravelly old wizard"
```

**Options:**

- `--description` (required): Voice description (e.g. `A warm female voice`).
- `--sample-text`: Sample text for the voice preview (auto-generated if omitted).
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--json`: Machine-readable JSON output.

### generate save-voice

Persist a designed voice so it can be used for TTS. Returns a permanent voice ID.

```bash
rundot generate save-voice --generated-voice-id <temp-id> --voice-name "Wizard"
```

**Options:**

- `--generated-voice-id` (required): Temporary voice ID from a previous `design-voice` call.
- `--voice-name` (required): Display name for the saved voice (1–100 chars).
- `--voice-description`: Optional description (up to 1000 chars).
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--json`: Machine-readable JSON output.

### generate text

Run an LLM chat completion from a messages file. Result is written to **stdout**
(there is no `--out`). `--game-id` is optional: with a game ID (flag or
`game.config.prod.json`) the completion is billed to the game; without one the
completion is billed directly to the authenticated creator's credits.

```bash
rundot generate text --model claude-sonnet-5.5 --messages-file ./messages.json
```

The messages file is a JSON `AiMessage[]` array.

**Options:**

- `--model` (required): Model identifier (see `generate text-models`).
- `--messages-file` (required): Path to a JSON file containing an `AiMessage[]` array.
- `--system`: System prompt — a literal string, or `@path/to/file.txt` to read it from a file.
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided). Optional — when neither resolves, the completion bills the authenticated creator directly.
- `--response-format`: `text` (default), `json_object`, or `json_schema`.
- `--schema-file`: Path to a JSON Schema file. **Required** with `--response-format json_schema`; rejected otherwise.
- `--strict-schema`: Enable strict schema adherence (only valid with `--response-format json_schema`).
- `--temperature`, `--top-p`, `--top-k`, `--max-tokens`, `--max-completion-tokens`: Sampling controls.
- `--tools-file`: Path to a JSON `Tool[]` array. `--tool-choice`: `auto`, `any`, `none`, or a tool name.
- `--stop`: Stop sequence (repeat up to 4×). `--seed`, `--presence-penalty`, `--frequency-penalty`, `--n` (1–10).
- `--logprobs` / `--top-logprobs`, `--user`, `--safety-identifier`, `--tag` (repeatable).
- `--stream`: Stream deltas to stdout via SSE.
- `--json`: Machine-readable JSON output.

### generate text-models

List the text-completion models available to your game.

```bash
rundot generate text-models          # one model id per line
rundot generate text-models --json   # JSON array
```

### `image turnaround` _(beta)_

Produce a new camera-angle view of a source image via the Qwen multi-angle
model (`fal-ai/qwen-image-edit-2511-multiple-angles`). The output preserves the
input image's aspect ratio. Beta-gated (set `RUNDOT_BETA_FEATURES=1`); prod-only;
requires an interactive `rundot login` session and a game id.

**Synopsis:**

```bash
rundot image turnaround --input <url|file|key> [--horizontal-angle N] [--vertical-angle N] [--num-images N] [--out path] [--force] [--game-id id]
```

**Options:**

- `--input` (required): HTTPS URL, app file key, or local file path of the input image.
- `--horizontal-angle`: Azimuth in degrees (0–360): `0`=front, `90`=right, `180`=back, `270`=left.
- `--vertical-angle`: Elevation in degrees (-30–90): `-30`=low-angle, `0`=eye-level, `90`=bird's-eye.
- `--num-images`: Number of variants to generate in one call (1–4, default 1).
- `--out`: Output path for the result (default: `{input-stem}_turnaround.png`). With `--num-images > 1`, results are written as `{stem}_1.png`, `{stem}_2.png`, … next to that path.
- `--force`: Overwrite existing output without prompting.
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided).
- `--env`: Environment — prod-only. (Series-internal)

At least one of `--horizontal-angle` / `--vertical-angle` is required (a
turnaround with no angle is a no-op). Cost scales with the input resolution
(priced per-megapixel) **and** with `--num-images` — N images are billed N× the
single-image cost.

**Example** — a 90° right-side view of a landscape background:

```bash
rundot image turnaround --input ./bg.png --horizontal-angle 90 --out ./bg_right.png --game-id my-game
```

**Example** — four angle variants in one call (billed 4×):

```bash
rundot image turnaround --input ./hero.png --horizontal-angle 45 --num-images 4 --out ./hero_angle.png --game-id my-game
```

### `image edit` _(beta)_

Apply a text-instructed edit to one or more source images via Seedream 5.0 Pro
Edit (`bytedance/seedream/v5/pro/edit`). Unlike `generate`, this model *requires*
input images — it cannot produce an image from a bare prompt. Beta-gated (set
`RUNDOT_BETA_FEATURES=1`); prod-only; requires an interactive `rundot login`
session. The game id is optional — omit it to bill the authenticated creator.

**Synopsis:**

```bash
rundot image edit --prompt <text> --input <url|file|key> [--input ...] [--image-size 1K|2K] [--out path] [--force] [--game-id id]
```

**Options:**

- `--prompt` (required): Instruction describing the edit to apply.
- `--input` (required, repeatable): HTTPS URL, app file key, or local file path of an input image. Up to 10; more than 10 is rejected. App file keys resolve through the game's files API, so they require `--game-id`; a gameless call rejects them with a 400.
- `--image-size`: Output resolution — `1K` (default) or `2K`. `2K` costs double per image.
- `--out`: Output path for the result (default: `{first-input-stem}_edit.png`).
- `--force`: Overwrite existing output without prompting.
- `--game-id`: Game ID (reads from `game.config.prod.json` if not provided; omit for a creator-billed call).
- `--env`: Environment — prod-only. (Series-internal)

Each extra input image beyond the first adds a small surcharge, so pass only the
references the edit actually needs.

**Example** — restyle an image:

```bash
rundot image edit --prompt "make it winter, add falling snow" --input ./bg.png --out ./bg_winter.png --game-id my-game
```

**Example** — compose using several references at 2K:

```bash
rundot image edit --prompt "put the character from image 1 into the scene from image 2" \
  --input ./hero.png --input ./scene.png --image-size 2K --out ./composed.png
```

### generate 3d

Generate a 3D model (GLB) from a text prompt or an input image.

`generate 3d`, `remesh-3d`, `retopo-3d` and `rig-3d` accept `--wait`: wait until the model is saved before exiting. They already do; pass it from scripts that need the file when the command returns.

```bash
# Text-to-3D generation
rundot generate 3d --mode text-to-3d --prompt "A fantasy treasure chest" --out ./chest.glb

# Image-to-3D generation
rundot generate 3d --mode image-to-3d --image-url https://example.com/item.png --out ./item.glb

# Machine-readable receipt output
rundot generate 3d --mode text-to-3d --prompt "A stone pillar" --json
```

**Options:**

- `--prompt`: Text prompt for 3D generation (required for `text-to-3d`).
- `--image-url`: URL of the input image (required for `image-to-3d` if you do not provide `--image-file-key`).
- `--image-file-key`: Creator-storage file key of the input image.
- `--mode`: Generation mode: `image-to-3d` or `text-to-3d` (default: `image-to-3d`).
- `--provider`: 3D provider id (default: `hunyuan3d-v3.1-pro`). An unknown id is rejected with the list of accepted providers.
- `--quality`: Generation quality: `draft`, `standard`, `high` (default: `standard`).
- `--seed`: Reproducibility seed. Some providers ignore it.
- `--back-image-url`, `--left-image-url`, `--right-image-url`, `--top-image-url`, `--bottom-image-url`: Additional view images for `image-to-3d`. Only some providers accept multi-view input, and the number of views varies by provider.
- `--game-id`: Game ID for billing (optional; omitted values bill the creator account).
- `--max-credits`: Maximum credits allowed for generation (non-negative safe integer).
- `--out`: Output file path (default: `output.glb`).
- `--force`: Overwrite the destination file if it exists.
- `--json`: Machine-readable JSON output.

**Machine receipt (`--json`):**

When you specify `--json`, the command writes a single JSON receipt line to standard output only after it saves the model file and the metadata sidecar:

```json
{
  "generationId": "gen-abc12345",
  "filePath": "output.glb",
  "provider": "hunyuan3d-v3.1-pro",
  "mode": "text-to-3d",
  "quality": "standard",
  "seed": 42
}
```

The command suppresses terminal spinners and progress lines during JSON output. If generation, download, or sidecar writes fail, the command emits no receipt to standard output and writes errors to standard error.

**Metadata sidecar:**

The command writes a `<output>.json` sidecar file next to the model. It records:
- `generationId`: The remote generation identifier.
- `prompt`: The approved prompt text.
- `provider`: The selected provider.
- `mode`: The generation mode.
- `quality`: The selected quality preset.
- `gameId`: The billing game ID if provided.
- `clientRef`: The correlation identifier if provided.
- `outputPath`: The saved file path.
- `status`: Set to `"pending"` before download, and updated to `"saved"` after the file is saved.
- `sha256`: The SHA-256 hash of the saved artifact.

The command writes the sidecar immediately after the API returns a generation ID and before the download starts. This step preserves the remote generation identity if the download fails.

### generate animate-3d

Generate 3D character animation clips from a local GLB model or a previous rig. Saves the rigged base model and all requested canonical animation clips (`anim_<name>.glb`).

```bash
# Animate a local GLB model with canonical presets
rundot generate animate-3d --input public/models/hero.glb --source-sha256 e3b0c4... \
  --animations idle,walk --max-credits 800 --client-ref "hero-anim" \
  --out-dir public/assets/animations3d/hero --json

# Resume missing downloads from existing receipt
rundot generate animate-3d --out-dir public/assets/animations3d/hero --resume --json
```

**Options:**

- `--input`: Local GLB model path (max 23 MiB). Mutually exclusive with `--rig-id`.
- `--source-sha256`: Expected SHA-256 hex digest of the input GLB model. Verified before upload.
- `--animations`: Canonical animation presets: `idle`, `walk`, `run`, `jump` (1 to 4 unique presets, comma-separated or space-separated).
- `--rig-id`: Legacy rig task ID from a previous `rig-3d` call (mutually exclusive with `--input`).
- `--out-dir`: Destination directory for the model and clip bundle (default: current directory).
- `--max-credits`: Maximum credits allowed for generation (non-negative safe integer).
- `--client-ref`: Opaque correlation ID echoed in job events and receipt.
- `--game-id`: Game ID for file upload and billing (optional; with no game, the upload uses your creator storage and the call bills you).
- `--force`: Overwrite existing files in legacy mode.
- `--resume`: Download missing outputs from known URLs in existing sidecar without re-submitting.
- `--json`: Machine-readable JSON output.

**Studio workflow and output bundle:**

1. The CLI verifies that output files and sidecars do not conflict.
2. The CLI reads the local input GLB, validates GLB2 magic bytes, chunk lengths, and JSON chunk (≤ 23 MiB), and verifies `--source-sha256`.
3. The CLI normalizes animations to canonical set (`idle`, `walk`, `run`, `jump`).
4. The CLI uploads the source GLB privately via `FilesApiClient`.
5. The CLI writes an atomic pending intent sidecar at `<out-dir>/model.glb.json` with status `"dispatching"`.
6. The CLI calls `POST /v1/threedgen/{gameId}/sync-animate`, or `POST /v1/threedgen/sync-animate` with no game.
7. The CLI updates the sidecar to `"download_pending"` with model and clip URLs.
8. The CLI downloads rigged base model `<out-dir>/model.glb` and every requested clip `<out-dir>/anim_<name>.glb` (≤ 23 MiB each) and validates GLB2 structure on each file.
9. If any clip fails or is missing, the command fails and does not mark the receipt as `"saved"`.
10. When all files are verified and durable, the CLI writes `<out-dir>/model.glb.json` with status `"saved"`.

> **Related generation commands.** The other 3D commands are in the same
> group: `generate remesh-3d`, `generate retopo-3d` (`--polygon-type` and
> `--face-level`), and `generate rig-3d`. Image-utility commands
> (`image depth`, `image remove-bg`, `image upscale`) live outside the
> `generate` group.

## Assets

Generated assets (images, audio, 3D models) are stored in RUN's bucket
and count against your **creator storage cap**, which is global across all your
games. `rundot assets` is how you see what is using that space and reclaim it.

Like the generate commands, `--game-id` is optional: omit it (and run outside a
game directory) to operate on your **gameless** creator assets; pass it — or run
inside a directory whose `game.config.*.json` names a game — to operate on that
game's.

### assets list

```bash
rundot assets list                        # your gameless assets, all services
rundot assets list --service imagegen     # one service
rundot assets list --game-id my-game      # a game's assets
rundot assets list --status removed       # already-removed entries
```

Sweeps all four generation services by default and prints each asset's id, size,
prompt, and creation time, followed by the total counted against your quota.
Use the printed id with `assets rm`.

### assets rm

```bash
rundot assets rm <generation-id> --service imagegen
rundot assets rm <generation-id> --service audiogen --game-id my-game
```

`--service` is required: each service partitions its generations separately, so
the id alone is ambiguous. Removal quarantines the stored object and **returns
its bytes to your storage quota**.

## Intel Commands

Competitive market intelligence for creators — rankings, modeled downloads,
Steam and Roblox census metrics, ad-creative galleries, and full competitor
dossiers. The `rundot-market-intel` skill teaches coding agents how to read
these figures (coverage, units, period, nulls) and write a cited brief.

**Access & pricing.** Intel is gated to paying creators (creator tier or
higher) and switchable via a server-side kill-switch. One exception:
`trending` is free for any signed-in user. Intel is priced in RUN.world
credits (1,000 credits = $1):

| Action | Cost |
|---|---|
| `trending` | Free for any signed-in user (rate-limited) |
| `search`, `snapshot`, `whats-hot`, `zeitgeist`, `balance` | Free with a creator tier (rate-limited) |
| `dossier` download of an existing dossier | A free weekly allowance per tier (creator 1 … max 5), then **1,000 credits** each |
| `dossier --generate` (build a dossier that doesn't exist yet) | **10,000 credits**, charged only on success |

Every command is **agent-operable**: each supports `--json` for structured
output, and non-interactive spending is flag-driven — no command ever charges
credits without an explicit `--confirm-spend` or `--generate` flag. In an
interactive terminal, `--generate` also asks for confirmation; pass `--yes` to
skip it. Without the flag, a paid action prints the structured cost (and your
balance) and exits non-zero.

### intel search

```bash
rundot intel search "Slay the Spire"     # match by game name
rundot intel search "Mega Crit" --json   # match by developer; JSON output
```

Lists matching games (by name **or** developer). Each hit is flagged whether a
dossier is `ready` to download or must be `generate`d. Free.

### intel snapshot

```bash
rundot intel snapshot "Slay the Spire"
rundot intel snapshot 553834731 --json
rundot intel snapshot steam:646570
rundot intel snapshot roblox:994732206
rundot intel snapshot roblox:994732206 --json
```

Free headline metrics: top rank, chart history, cross-store linked IDs, rating
velocity, modeled downloads (`Est.` band), concurrent players, CCU peak/history,
Steam owners and monthly owners trajectory (`Est.` bands) where listed, and
active-creative counts. Steam snapshots also include price, release, genres, top
weighted tags, English/all-language review summaries, average/median/2-week
playtime, Popular Upcoming / Top Wishlisted ranks and hype score, and recent
English review snippets (`--json`). iOS snapshots include App Store rating,
version, price, release date, genres, and description (`--json`); Android
snapshots include Google Play install brackets, rating/review counts, score,
genre, and price. Roblox snapshots include playing count, lifetime visits,
favorites, votes, genres, creator, and historical daily series (up to 90
observed days). Use `intel search` first when a name is ambiguous, then pass the
exact `steam:` or `roblox:` app ID.

### intel dossier

```bash
# See every dossier that already exists and whether you own it:
rundot intel dossier list
rundot intel dossier list --limit 10 --offset 10 --json

# Preview contents and pricing without charging:
rundot intel dossier "Slay the Spire" --preview

# Free within your weekly allowance:
rundot intel dossier "Slay the Spire"

# Beyond the allowance, authorize the 1,000-credit overage:
rundot intel dossier "Slay the Spire" --confirm-spend

# If no dossier exists yet, authorize generating one (10,000 credits):
rundot intel dossier "Slay the Spire" --generate
rundot intel dossier "Slay the Spire" --generate --yes  # skip the interactive prompt
```

The full report: snapshot + qualitative teardown (signed, time-limited document
and screenshot URLs, including `ua-creatives.md` when confirmed ad creatives exist,
and `teardown.evidenceQuality` indicating whether gameplay footage or store
screenshots grounded the teardown) + the UA creative gallery (ranked across
evergreen winners, media-backed creatives, and recent launches, with signed
poster/keyframe/video URLs, longevity, platforms, and Meta coverage notes). Without
`--confirm-spend` an
overage prints the cost and exits non-zero; without `--generate` a missing
dossier prints the generation cost and exits non-zero. The free weekly allowance
applies only to downloading a dossier that already exists; it cannot fund
generation. Generation is charged only once the dossier is downloadable. A
successful human-readable download prints a receipt showing either the free
coupon consumed and reset date or the credits charged and balance afterward.

### intel whats-hot

```bash
rundot intel whats-hot
```

The iOS "What's Hot" daily digest (chart movers). Free. It has no Roblox, Steam, or Android rows today. Use `zeitgeist` for those platforms.

### intel zeitgeist

```bash
rundot intel zeitgeist
rundot intel zeitgeist --json
```

The weekly cross-platform digest (Mobile, PC, Roblox, Video, Search) plus upcoming
events and awareness windows (`thisWeek`, `nextMonth`, `next90`). Free.

### intel balance

```bash
rundot intel balance
```

Your credit balance, free allowance total/reset, existing dossier count, and any
pending generations. Pending generations show the credits committed to them and
are charged when each completes. The free allowance is explicitly for existing
dossier downloads only — it cannot be used to generate one.

### intel trending

```bash
rundot intel trending
rundot intel trending --store steam --limit 5 --json
```

The daily board of emerging games: hot breakouts, upcoming launches, and
sustained iOS climbers, each with its dossier status (`ready`, `pending`,
`missing`, or `unavailable`). Built once per day after the chart collects.
Free for any signed-in user. Dossier commands print only when your tier
can open dossiers. Top emerging games with no dossier are started
automatically at system cost, within a small daily cap, so they are often
ready before you ask. (The weekly What's Hot email is retired. This board
is its replacement.)

### intel mechanic-trends

```bash
rundot intel mechanic-trends
rundot intel mechanic-trends --platform ios --limit 10
rundot intel mechanic-trends --json
```

External gameplay mechanic trends across Steam worldwide `top-played`, US iOS
(`top-free`, `top-paid`, `top-grossing`), and US Google Play (`top-free`,
`top-paid`, `top-grossing`). Groups top-50 chart games by theme-free gameplay
mechanic and compares two adjacent seven-day windows (`currentShare`,
`changePercentagePoints`, `contributingGames`, and `leadingGameShare` to flag
single-hit concentration), plus Steam release counts for classified games. Free
(subscriber-gated). Use `--platform <steam|ios|google_play>` to filter signals,
`--limit <1-100>` to bound text rows per signal, and `--json` for the raw v1
feed.

## Social Launch Packet Commands

_(beta)_ Generate platform-specific launch posts for a game, work the posting
checklist, and verify which steps are genuinely finished. All commands resolve the
game from the local game config or accept `--game-id`.

| Command | What it does |
|---|---|
| `rundot socials prepare` | Generate a launch packet (3 caption variants + a tracked link per platform) |
| `rundot socials status` | Show the posting checklist (`--json` for machine output) |
| `rundot socials next` | Show the next unposted platform to act on (`--json`) |
| `rundot socials open` | Print composer URL + copy text for a platform (`--json`) |
| `rundot socials promo` | Generate game-grounded platform promo image(s) and save every provider result |
| `rundot socials mark-posted` | Record a published post URL for a platform |
| `rundot socials verify` | Check which steps are **finished** |
| `rundot socials profile set` | Configure your creator social profile (Discord webhook, tone, hashtags, footer, CTAs) |
| `rundot socials profile show` | Show the current social profile (the webhook is reported as configured/not, never printed) |

### Configure your social profile

Your social profile is **per-creator, not per-game** — set it once and it applies
to every game you publish. It customizes the generated copy and enables Discord
auto-posting. It's optional (`prepare` works without it), but setting at least a
Discord webhook is recommended.

```bash
rundot socials profile set \
  --discord-webhook "https://discord.com/api/webhooks/…" \
  --discord-username "yourname" \
  --discord-role-ping "123456789012345678" \
  --tone "hyped but humble" \
  --hashtags "indiegame,h5games" \
  --cta "Play now,Drop a comment" \
  --footer "Made with RUN.world"
```

| Option | Purpose |
|---|---|
| `--discord-webhook <url>` | Discord incoming webhook. Stored as a write-only secret and used to auto-post. |
| `--discord-username <name>` | Your handle in RUN's community Discord. |
| `--discord-role-ping <roleId>` | Discord role id to ping on announcements. |
| `--tone <text>` | Copy tone, e.g. `"hyped but humble"`. |
| `--hashtags a,b,c` | Hashtags to weave into captions. |
| `--footer <text>` | Footer appended to copy. |
| `--cta "a,b"` | Preferred calls-to-action. |

Pass at least one option. Inspect the current profile any time with `rundot socials profile show`.

### When is a step finished?

A step counts as **finished** once it's both:

1. **Posted** — Discord auto-posts; the others are recorded via `mark-posted` (and,
   where possible, confirmed live via the platform).
2. **Clicked by someone who isn't you** — at least one click on the step's tracked
   link from a profile that isn't the creator's.

`verify` reports one of three states per platform:

- `not posted` — nothing posted yet.
- `awaiting click` — posted, but no non-creator click yet. **Not done** — it's
  waiting for 1 click that isn't you.
- `finished ✓` — posted and clicked by someone other than you.

TikTok and Instagram have no tracked link (search-only), so they can be
`mark-posted` but aren't finishable in this version.

```bash
# Human-readable table with a State column
rundot socials verify

# Verify a specific packet, machine-readable
rundot socials verify --packet <packetId> --json

# Verify a specific game
rundot socials verify --game-id my-game
```

## Storage Commands

Inspect and recover a player's `appStorage` (the per-player key-value store games
read and write at runtime). These commands operate on a single player's bucket,
identified by their profile ID.

All storage commands accept `--scope` (`app` default, or `owner` — the bucket
shared across every game the creator owns) and `--game-id` (reads from
`game.config.prod.json` if omitted).

### storage keys

List every key in a player's bucket.

```bash
rundot storage keys <profile-id> [--scope app|owner] [--save <file>]
```

### storage get

Read a single value.

```bash
rundot storage get <profile-id> <key> [--scope app|owner] [--format auto|json|raw] [--save <file>]
```

`--format` defaults to `auto`.

### storage set

Write a single key. The value is stored as a string.

```bash
rundot storage set <profile-id> <key> <value> [--scope app|owner]
```

### storage remove

Remove a single key. **Not** confirmation-gated — it runs immediately.

```bash
rundot storage remove <profile-id> <key> [--scope app|owner]
```

### storage clear

Wipe a player's entire bucket. **Destructive** — prompts for confirmation
(aborts in a non-interactive shell unless you pass `--yes`).

```bash
rundot storage clear <profile-id> [--scope app|owner] [--yes]
```

### storage usage

Show item/byte counts against quota for a player's bucket.

```bash
rundot storage usage <profile-id> [--scope app|owner] [--save <file>]
```

### storage export

```bash
rundot storage export (<profile-id> | --username <name>) [--game-id <id>] [--scope app|owner] [--as-of <iso>] [--save <file>]
```

Grabs a player's storage bucket and writes a portable snapshot JSON
(`{ env, profileId, gameId, scope, asOf, capturedAt, data }`). With `--save`, the
snapshot is written to a file and a summary is printed; without it, the snapshot
JSON is printed to stdout.

* Identify the player by `<profile-id>` **or** `--username <name>` (not both).
  `--username` resolves the name to its profile ID for you (same lookup as
  `rundot profile search`); it errors, listing candidates, when the name has no
  exact match or is ambiguous, so pass the ID directly in that case.

* `--scope` is `app` (default) or `owner`. **`owner` snapshots are
  export/inspect-only and cannot be imported** — the owner bucket is shared
  across every game the creator owns for that player.
* `--as-of <iso>` reads the bucket as it existed at a past minute via Firestore
  Point-In-Time Recovery (PITR). The reachable window is **the last 1 hour unless
  PITR is enabled on the database, in which case up to 7 days** (counting forward
  from when PITR was enabled). A timestamp outside that window returns a recovery
  window error.
* The snapshot file contains **player data (PII)** — store it somewhere
  gitignored and delete it when you are done.
* PITR data may include records the player later deleted. **Do not use `restore`
  to undo a player's erasure.**

### storage import

```bash
rundot storage import <profile-id> --file <snapshot> [--game-id <id>] [--yes]
```

Restores a snapshot's `data` into the target profile's `app` bucket via the
restore endpoint. This is destructive — it **replaces** all of the target
profile's `app` storage — so it prompts for confirmation unless `--yes` is
passed.

* Requires the **app owner** role (editors are rejected).
* Only `app`-scope snapshots are importable; `owner` snapshots are rejected.
* `import` refuses to proceed if the snapshot's `gameId` does not match the
  resolved target game, or if the snapshot's `env` does not exactly match the
  CLI's current environment (game IDs can be reused across environments).
* Restoring into a different `profile-id` than the snapshot's (the normal repro
  path — into a test profile you control) is allowed but warns first.

### storage data

```bash
rundot storage data <profile-id> [--game-id <id>] [--scope app|owner] [--as-of <iso>] [--format table|json|raw] [--save <file>]
```

Views a player's current storage. `--as-of <iso>` views a past version via PITR
without writing a snapshot file (same window and recovery-window behavior as
`storage export --as-of`).

## Files Commands

Operator commands over player file storage (binaries — images, videos, voices).
All commands accept `--game-id <id>` (or resolve it from `game.config.*.json`).

### files list

```bash
rundot files list <profile-id> [--limit <n>] [--cursor <cursor>] [--prefix <prefix>] [--json] [--game-id <id>]
```

List a player's files. Paginates with `--limit`/`--cursor` (the output prints a
`nextCursor:` line when more pages exist — pass it back as `--cursor` for the
next page); `--prefix` narrows to a key prefix; `--json` emits machine-readable
output.

### files get

```bash
rundot files get <profile-id> <key> [--json] [--game-id <id>]
```

Show metadata for one file. `--json` emits machine-readable output.

### files usage

```bash
rundot files usage [profile-id] [--json] [--game-id <id>]
```

Show file storage usage, app-wide or for one player. `--json` emits
machine-readable output.

### files upload

```bash
rundot files upload <file> [--profile-id <id>] [--key <key>] [--visibility <private|public>] [--game-id <id>]
```

Upload a file. With `--profile-id`, writes into that player's file space
(operator restore, audit-logged server-side); without it, writes to your own
developer file space.

### files creator-list / files creator-delete

```bash
rundot files creator-list [--limit <n>] [--cursor <cursor>] [--prefix <prefix>] [--json]
rundot files creator-delete <key> [--yes]
```

List or delete files in your gameless creator storage (the partition
`rundot generate` uploads local references to when there is no game).
Deleting refunds the file's storage quota at once. Transient reference
uploads (`_rundot-ref-` keys) to gameless creator storage also expire on
the server after 7 days; uploads to a game's storage stay until deleted.

### files delete / files clear

```bash
rundot files delete <profile-id> <key> [--yes] [--game-id <id>]
rundot files clear <profile-id> [--yes] [--game-id <id>]
```

Delete one file, or every file a player has (both require `--yes`).

## UGC Commands

Manage User-Generated Content (UGC) entries, multi-author collaborator permissions, and moderation queues via `rundot ugc`.

All UGC commands accept `--game-id` (reads from `game.config.prod.json` or `game.config.local.json` if omitted) and `--env` (`prod` by default, or `staging`/`dev`/`local`).

### ugc list

List public UGC entries for a game.

```bash
rundot ugc list [--mine] [--limit <n>] [--cursor <token>] [--save <file>] [--game-id <id>]
```

| Option | Description |
|--------|-------------|
| `--mine` | Show only entries authored by the authenticated user |
| `--limit <n>` | Maximum number of entries to return (default: 20) |
| `--cursor <token>` | Pagination cursor |
| `--save <file>` | Save JSON response to a local file |
| `--target-app-id <id>` | Target app ID for cross-app UGC |

### ugc get

Get full details and payload of a UGC entry as JSON.

```bash
rundot ugc get <entry-id> [--save <file>] [--game-id <id>]
```

### ugc publish

Publish a new UGC entry. The data payload is capped at 100KB locally.

```bash
rundot ugc publish --content-type <type> --title <title> (--data-file <path> | --data <json>) [--tags <csv>] [--public] [--json] [--dry-run] [--game-id <id>]
```

| Option | Description |
|--------|-------------|
| `--content-type` | Content type for the entry (required) |
| `--title` | Title for the entry (required) |
| `--data-file` | Path to JSON payload file (mutually exclusive with `--data`) |
| `--data` | Inline JSON string payload (mutually exclusive with `--data-file`) |
| `--tags` | Comma-separated list of tags |
| `--public` | Set entry visibility to public (default: true) |
| `--dry-run` | Validate arguments and payload without submitting |
| `--json` | Output raw JSON response |

### ugc cross-app-create

Publish a UGC entry targeting another app (cross-app UGC).

```bash
rundot ugc cross-app-create --target-app-id <app-id> --content-type <type> --title <title> (--data-file <path> | --data <json>) [--tags <csv>] [--public] [--json] [--dry-run]
```

### ugc update

Update metadata or data payload on an entry you own.

```bash
rundot ugc update <entry-id> [--set title=<title>] [--set public=true|false] [--set tags=<csv>] [--data-file <path> | --data <json>] [--dry-run] [--json]
```

### ugc delete

Delete an entry you own. **Destructive** — prompts for confirmation (aborts in non-interactive shells unless `--yes` is passed).

```bash
rundot ugc delete <entry-id> [--yes] [--game-id <id>]
```

### ugc shared

List UGC entries that other authors have shared with you as an editor.

```bash
rundot ugc shared [--content-type <type>] [--limit <n>] [--cursor <token>] [--game-id <id>]
```

### ugc members

Manage collaborators (editors) on a UGC entry you own:

```bash
# List owner and editors
rundot ugc members list <entry-id> [--game-id <id>]

# Add a collaborator
rundot ugc members add <entry-id> --profile <profile-id> [--game-id <id>]

# Remove a collaborator (or leave an entry shared with you)
rundot ugc members remove <entry-id> --profile <profile-id> [--game-id <id>]
```

### ugc admin

Administrative commands for game owners and editors (requires owner or editor role):

```bash
# Browse all entries (including private and soft-removed)
rundot ugc admin browse [--content-type <type>] [--public true|false] [--limit <n>] [--cursor <token>]

# Soft-remove an entry from the public catalog (Destructive — prompts or requires --yes)
rundot ugc admin remove <entry-id> [--yes]

# List user moderation reports
rundot ugc admin reports [--status pending|reviewed|dismissed] [--limit <n>]

# Resolve a moderation report
rundot ugc admin resolve <report-id> --action reviewed|dismissed

# Publish an entry as a designated system author (for cold-start seeding)
rundot ugc admin publish --author-id <uid> --author-name <name> --content-type <type> --title <title> (--data-file <path> | --data <json>)

# Update an entry as admin (with author reassignment or --skip-moderation)
rundot ugc admin update <entry-id> [--set author=<profile-id>] [--set title=<title>] [--skip-moderation] [--data-file <path> | --data <json>]
```

## Leaderboard Commands

Inspect and moderate live leaderboards, cohort buckets, and anti-cheat bans. Every command accepts `--game-id <id>` (falls back to `game.config.*.json`) and `--env`.

```bash
# Show leaderboard config and instance IDs for a date (defaults to today)
rundot leaderboard config [--date <iso-date>] [--save <path>] [--game-id <id>]

# List top scores for a global board or cohort bucket ID (--details adds metadata/telemetry/anti-cheat; --json prints raw JSON)
rundot leaderboard scores <leaderboard-id> [--include-shadow-banned] [--limit <n>] [--details] [--json] [--save <path>]

# Audit top scores or frozen unsettled reward cohorts using a local NDJSON verifier executable
rundot leaderboard audit <leaderboard-id> --top 50 --verifier <exe> [--verifier-arg <arg>...] [--verifier-version <ver>] [--action none|remove|ban] [--cache <path>] [--timeout-sec <n>]
rundot leaderboard audit --pending-cohorts [--mode <mode>] [--period <period>] --verifier <exe> [--verifier-arg <arg>...] [--action none|remove|ban] [--release] [--cache <path>]

# View a player's score, trust state, and cohort bucket/tier details (JSON)
rundot leaderboard player <leaderboard-id> <profile-id> [--save <path>]

# View summary stats for a board or cohort bucket
rundot leaderboard stats <leaderboard-id> [--save <path>]

# Remove one player's score or reset all scores on a board
rundot leaderboard remove <leaderboard-id> <profile-id>
rundot leaderboard reset <leaderboard-id> --confirm

# Shadow-ban across all boards & cohort buckets (also voids pending unclaimed league rewards)
rundot leaderboard ban <profile-id> --reason "<text>"
rundot leaderboard unban <profile-id>

# List all shadow-banned players for the game
rundot leaderboard shadowbanned [--limit <n>] [--save <path>] [--game-id <id>]
```

- **Cohort buckets:** `leaderboard scores`, `player`, `stats`, `remove`, and `reset` all accept the cohort bucket ID returned by the API. Calling `leaderboard player <baseId> <profile-id>` returns a `cohort` object (`bucketId`, `tierKey`, `lane`, `quarantined`, `periodInstance`) when the global board ID and profile identify one cohort assignment.
- **Banning & rewards:** `rundot leaderboard ban` moves scores to shadow across every discovered global board and cohort bucket and voids pending unclaimed league rewards for that player (unbanning restores board visibility but does not restore voided rewards).
- **Post-hoc auditing & cohort release:** `rundot leaderboard audit` pipes score details as NDJSON to `--verifier` on stdin and expects one `{ profileId, verdict: "pass"|"fail"|"skip", computedScore?, reason? }` JSON object per line on stdout. Mutations run only after a clean exit `0` with complete verdicts; `--action remove` calls the conditional removal endpoint with `expectedScore` / `expectedSubmittedAt` preconditions (`409` reported as `stale`). `--cache` requires `--verifier-version` and also hashes local verifier file contents. With `--pending-cohorts --release`, all real participants in each frozen bucket are audited and settled with a verified SHA-256 score-set digest (refusing partial `--top` audits).

## Rooms Commands

`rundot rooms` shows a multiplayer game's live rooms, inspects one, reads their logs, shows their health by day, saves or kills one, and closes them, for example to move players off an older server bundle after a deploy. `rooms state` and `rooms db` download and delete what the rooms store: persistent and singleton room state, and the game's database. It works on one game: `--game-id`, or the `gameId` in the current folder's `game.config.<env>.json`. It needs a `rundot login` session for an owner or editor of the game, or the game's `rk_` API key (`rundot login --api-key-stdin`); a key for another game is refused. Every command accepts `--env` (the active env by default).

```bash
# The game's live rooms: type, kind, code (or persistent key), players, bundle, age, idle time, pending close
rundot rooms list [--json]
rundot rooms list --watch [--interval <seconds>]
rundot rooms list --ended [--limit <rooms>] [--json]

# Close rooms. Pick exactly one scope; previews the rooms and players, then confirms (or --yes)
rundot rooms close --outdated            # rooms still on an older bundle than their tag points at
rundot rooms close --all                 # every live room
rundot rooms close --type <roomType>     # every room of one type
rundot rooms close --room <code>         # one room, by its join code
rundot rooms close --type <roomType> --key <persistentKey>   # one persistent room
#   [--grace <seconds>] [--yes] [--no-wait]

# Follow or cancel a close by the id `rooms close` printed
rundot rooms close-status <close-id>
rundot rooms close-cancel <close-id>

# The game's room logs, one page: room code's console.* and this.log, its errors, and each room's lifecycle
rundot rooms logs [--since <15m|ISO>] [--until <15m|ISO>] [--room <code-or-id>] [--type <roomType>]
                  [--level <debug|info|warn|error>] [--limit <lines>] [--json]

# One live room now: bundle, instance, CPU, crashes, and from its instance: throttled, players, idle timer, last save, heap
rundot rooms inspect <code> [--json]
rundot rooms inspect --type <roomType> --key <persistentKey> [--json]

# The game's room health per UTC day, then its rooms, players and CPU now
rundot rooms stats [--days <1-30>] [--json]

# Save one live room's state now, and report whether it landed
rundot rooms save <code> [--no-wait] [--json]
rundot rooms save --type <roomType> --key <persistentKey> [--no-wait] [--json]

# End one live room now, even if its save fails; shows the room, then confirms (or --yes)
rundot rooms kill <code> [--yes] [--no-wait] [--json]
rundot rooms kill --type <roomType> --key <persistentKey> [--yes] [--no-wait] [--json]

# Remove one player from one live room (by id, or a username only one player in it has); shows both, then confirms (or --yes)
rundot rooms kick <code> --player <player> [--block] [--reason <text>] [--yes] [--no-wait] [--json]
rundot rooms kick --type <roomType> --key <persistentKey> --player <player> [--block] [--reason <text>] [--yes] [--no-wait] [--json]

# Stop new players joining one live room, or lift that lock; players already in it stay
rundot rooms lock <code> [--no-wait] [--json]
rundot rooms lock --type <roomType> --key <persistentKey> [--no-wait] [--json]
rundot rooms unlock <code> [--no-wait] [--json]
rundot rooms unlock --type <roomType> --key <persistentKey> [--no-wait] [--json]

# Stored room state: list it, download one room's as JSON, delete one, or clear old singleton versions
rundot rooms state list [--type <roomType>] [--kind persistent|singleton] [--cursor <cursor>] [--json]
rundot rooms state get --type <roomType> (--key <persistentKey> | --version <bundleVersion>) [-o <file>]
rundot rooms state delete --type <roomType> (--key <persistentKey> | --version <bundleVersion> | --stale) [--yes] [--json]

# The game's database (this.services.db): list keys, usage against the quota, read or export, delete
rundot rooms db list [--prefix <prefix>] [--cursor <cursor>] [--json]
rundot rooms db usage [--prefix <prefix>] [--json]
rundot rooms db get <key> [-o <file>]
rundot rooms db get (--prefix <prefix> | --all) -o <file.ndjson>
rundot rooms db delete <key>... [--yes] [--json]          # up to 100 keys
rundot rooms db delete (--prefix <prefix> | --all) [--yes] [--json]
```

- **What a close does:** players are told their room ended. Persistent rooms save, and come back with their world on the next join, on the new bundle. Standard and match rooms come back empty.
- `list`: an empty list is normal, because rooms only exist while players are in them. A room's bundle is flagged `(outdated)` when its tag now points at a newer bundle, and `(unknown)` when the room recorded no tag. `IDLE` is coarse: the room server records activity at most every 5 minutes. Orphaned rooms (their instance stopped heartbeating) aren't listed and no close reaches them; the count is printed. If the server hit its 2000-room read cap, `list` warns that counts are lower bounds. `--json` prints the server's response on stdout and nothing else.
- `list --watch` refreshes every `--interval` seconds (default 5, minimum 2) until Ctrl+C. In a terminal it redraws one table; otherwise it prints a timestamped snapshot per refresh. Each crash takes one line here; plain `list` prints its stack. It can't be combined with `--json`.
- `list --ended`: a room that never started isn't listed; find it with `rooms logs --level error`.
- `close` with no scope asks which one in a terminal (outdated first), and fails in a non-interactive shell. Without `--yes` a non-interactive shell stops after the preview, like every destructive command. `--grace` (0–900 seconds, default 0) gives the game a countdown before the close; the close can be cancelled until it fires.
- `close` waits by default: it polls the close until every instance reported, up to 2 minutes past the close time, then prints what each instance closed and names any that never reported. It exits 0 only when every instance reported and no room failed to close. `--no-wait` returns once the close is accepted and prints the `close-status` (and, with a grace period, `close-cancel`) command.
- Nothing in scope: `--outdated` and `--all` exit 0 ("nothing to close"); `--type`, `--room` and `--key` exit 1, since a name that matches nothing is usually a typo.
- `close-cancel` answers 409 once the close fired, and 404 for a close that isn't this game's.
- `logs` reads one page: by default the last hour and 100 lines (`--limit` up to 200). The server sends the newest lines first; they print oldest first, as `time  LEVEL  ROOM  message`. A message's later lines (a stack) are indented under it, and control and format characters print as `\u{XXXX}`, so a logged string can't fake a line or drive the terminal. `ABCDEF#1` is room `ABCDEF` after its first crash recovery. `--since`/`--until` take a duration back from now (`30s`, `15m`, `2h`, `3d`) or an ISO time. When older lines exist, it prints the whole command for the next page: the same filters with fixed `--since`/`--until` and `--page`, as `--flag=value`, quoted so it pastes the same into a POSIX shell, PowerShell or cmd. If a value has characters no single quoting covers for all three, it lists the flags to add instead.
- What `logs` shows: room code's `console.*` and `this.log` (with any `child` context), errors it throws or logs with their stack, and the platform's lines about each room: started, crashed, recovering, recovered, CPU-throttled, stopped after not shutting down, and ended with why. Each room can log 50 lines or 64 KB per 10 seconds; a `logs dropped` line counts the rest. Lines are kept 30 days, and only from when room logs were switched on in that environment. A 429 means the platform's shared log-read budget is spent and says how long to wait; a 503 means room logs aren't available in that environment yet. `--json` prints the server's response on stdout and nothing else.
- Stack frames show the source file, line and column when the deployed build carries `dist/server-bundle.js.map` (the multiplayer plugin writes it); cloud-run maps them when it reads the logs. Without a map they show the bundle's line and column.
- `inspect` takes a join code (any case), or `--type` and `--key` for a persistent room. The live part comes from the instance hosting the room. If the instance doesn't answer within 3 seconds, or stopped heartbeating, or no longer hosts the room, the rest still prints, a `Live details unavailable: <reason>` line says why, and it exits 0. A code that matches no live room exits 1; ended rooms are in `list --ended`. The heap and event loop are sampled every 5 minutes, so a new room shows "not sampled yet".
- `stats` prints one row per UTC day, newest first (default 7 days, up to 30): rooms started, start failures, crashes, CPU throttles, CPU closes, forced ends, refusals (at the game's CPU cap, for server memory, at the per-player room limit, and at the per-game room limit), the peak game CPU and room count on one instance, and why rooms ended. Then the rooms and players now, and the game's CPU on each instance against its cap. The counts are best-effort: a crashed instance can lose up to a minute of them, rooms on an older room-server revision aren't counted, and counting started when the counter shipped. When the newest day has CPU cap refusals, or an instance is at 80% of its cap or more, a note explains the cap; refusals under the other limits each get a note saying which limit.
- `save` asks the room code for its state (3 seconds), writes it, and prints its size and time. It reports when the room code didn't answer, the room is recovering from a crash, the write failed, another server holds the room, the room is already ending, or the room keeps no state (standard and match rooms). It exits 0 only when the save landed.
- **Kill vs close:** a close is graceful. It saves a persistent room first and keeps the room running if that save fails or the room code doesn't answer. `kill` tries the same save, then ends the room either way, and cancels any close still counting down. The room reopens from its last save that landed; players hear their room was lost, not closed, and can't reconnect to it. For a room that keeps no state, `close --room <code>` is the gentler choice.
- `kill`, `save`, `kick`, `lock` and `unlock` wait for the room's server to answer, up to 60 seconds (a kill can take about half a minute while the room's code shuts down; the others answer at once). With no answer they say the action may still land and exit 1. `--no-wait` returns once the request is accepted. `kill --json` and `kick --json` need `--yes`, so no prompt mixes into the JSON. A room on an older room-server revision can't take the action: the command says so, and nothing is sent. A room that is ending answers that the action wasn't done, and exits 1.
- `kick` reads the room's players first (as `inspect` does). `--player` takes a player id, or a username exactly one player in the room has; a username two players share is refused, listing their ids. An id that isn't in the room is still sent, since the player may be joining. The kick removes the player's seat, connected or away: the room code hears `onPlayerLeave(playerId, 'kick')`, and a connected player gets `--reason` (at most 200 characters; default "Removed from the room by the game's creator") as an error, then their client gives up the room as `lost`. Without `--block` they can join again. With `--block` every later join of theirs, by code, key, matchmaking or a move, is refused with `KICKED` until the room ends; a persistent or singleton room that is hosted again lets them back in. It prints who was removed, or that the player wasn't in the room, and exits 0 either way. The room's log gets a line per kick.
- `lock` refuses every new join of the room with `ROOM_LOCKED`, the code the room code's own lock gives, and matchmaking passes over it. Players already in it stay, and away players can come back. The room code and its players aren't told. It lasts until `rooms unlock` or until the room ends (a room hosted again starts unlocked). Locking a locked room says so and exits 0. `unlock` lifts only this lock, never the room code's own: when the room code also has the room locked, it says joins stay refused until the room code unlocks it. Neither prompts. `inspect` shows `Locked:` (by room code, by you, or no) and `Blocked:` (the ids `kick --block` barred), on room servers that report them.
- `state list` reads 100 stored rooms a page and prints the command for the next one. `LIVE` means the room is running now; `STALE` (singletons only) means no tag serves that bundle version any more. Standard and match rooms store no state and aren't listed.
- `state get` prints one JSON document: the room's metadata, `encoding` (`json`, `zstd` or `legacy`), stored `bytes`, the decoded `state` and `clockSnapshot`. `-o` writes it to a file. A live room's copy is only as fresh as its last save: it warns on stderr, and `rooms save` first gets the current state. No stored state exits 1.
- `state delete` confirms first (`--yes` skips it; `--json` needs `--yes`). Afterwards the room starts with no saved state the next time it's hosted. It refuses a live room and exits 1, naming its code and the `rooms kill` command to run; if the kill's final save fails, the room's lease lapses within 30 seconds. **Kill then delete only resets a world nobody rejoins in between:** a game that rejoins its persistent key after `lost` hosts the room again, and the delete is refused again, so take players out first. Deleting state that's already gone says "nothing stored" and exits 0.
- `state delete --stale` lists the type's singleton versions first and names the ones it will delete: those no tag serves (counting a Playground artifact and the `private` tag's own version) and whose room isn't live. Each is checked again as it's deleted, so a version re-tagged mid-run survives; the result lists what was deleted and what was skipped, and why. It exits 0 even when it deleted nothing.
- A singleton delete (and `--stale`) is refused while a room-server revision that doesn't lease singleton rooms may still be running; try again once it's gone.
- `db list` shows each key's version, size and last update, 100 to a page. `db usage` shows the size and key count against the quota (5 GiB, 5M keys); with `--prefix` it counts only the keys under it, with no size. Expired keys count until they're removed.
- `db get <key>` prints the key's entry as JSON (`key`, `value`, `version`, `updatedAt`, `expiresAt` when set). `--prefix` or `--all` export to the `-o` file, one entry per line, with page progress on stderr. An export is a series of reads, not a snapshot. Ctrl+C stops it, keeps the lines written so far, and exits 130. Exports never include which player a key belongs to.
- `db delete` confirms with the number of matching keys (`--yes` skips it; `--json` needs `--yes`). An empty `--prefix` is refused; `--all` deletes everything. Deletes are unconditional, expired keys included, and a room writing a key at the same time can recreate it. A range delete pages through the keys that existed when it started and prints a running total. It stops after deleting twice the confirmed count or after 30 minutes, says how many keys still match, and exits 1; run it again to go on. A rate limit (429) waits 60 seconds and retries, up to 3 times in a row. Ctrl+C stops it and exits 130.
- **CPU budget and game cap:** each room has a budget of 50% of one CPU core. A room over it for 30 seconds is throttled (its ticks slow down), and one still over it after 2 minutes is closed. All of a game's rooms on one instance share a cap of 100%. At the cap, that instance refuses new rooms of the game; rooms already running carry on.

### rooms admin

`rundot rooms admin` is staff tooling for the sharded multiplayer room server, over cloud-run's `/v1/mp-rooms/admin` API (the same data as the admin panel's rooms page). Every command needs a `rundot login` session whose account has the admin role, and accepts `--env` (the active env by default).

```bash
# Live rooms, filtered client-side; --instance matches an id prefix
rundot rooms admin list [--game <gameId>] [--shard <shardId>] [--instance <instanceId>] [--orphaned] [--json]

# Shards, their instances, load against capacity, heartbeat age and revision traffic (live/canary/draining)
rundot rooms admin shards

# Close one room (every instance hosting it), or every live room of a game. Destructive: prompts, or requires --yes
rundot rooms admin close <room-id> [--delay <seconds>] [--yes]
rundot rooms admin close --game <gameId> [--delay <seconds>] [--yes]

# Follow or cancel a close by the id `rooms admin close` printed
rundot rooms admin close-status <close-id>
rundot rooms admin close-cancel <close-id>

# Show a game's room host (cloud-run or durable-objects), and whether Durable Objects would accept the game
rundot rooms admin backend status <gameId>

# Move a game's rooms to a host. --reason is required and kept with the placement
rundot rooms admin backend set <gameId> --host <cloud-run|durable-objects> --reason <text>

# Roll back DO-owned persistent/singleton worlds (state, R2->GCS history, chat) and move a game back to cloud-run
rundot rooms admin backend rollback-worlds <gameId> --reason <text> [--close-live]
rundot rooms admin backend rollback-worlds <gameId> --abort-migration
```

- `list` warns when the server hit its 2000-room read cap: the list is then incomplete and every count is a lower bound. A room's state is `live`, `orphaned` (its instance has no fresh heartbeat), or `closes in <t> [<close-id>]` when a close is pending.
- `close` authorizes the whole scope, not a list: the server re-resolves the scope when the close arrives. Before sending (with or without `--yes`) it prints the environment, the scope and an estimate of the rooms and players it covers right now, with a preview of those rooms. Orphaned rooms are skipped: nothing is listening on their instance. `--delay` is 0–900 seconds; the room server ignores a close more than 16 minutes ahead. Supports both Cloud Run and Durable Objects rooms when DO host control is configured.
- `close-cancel` works until the close fires; after that the server answers 409 and the CLI says it is too late.
- `close-status` lists each instance as `pending` until it reports. An instance reports once all its rooms have ended, so a delayed close reports after its delay.
- `backend status` prints the game's placement and the Durable Objects check: each blocker, and each room definition that fails. `backend set` to `durable-objects` runs the same check first (including the 64-seat preflight ceiling until Gate G5 passes). On a refusal it prints the blockers, exits 1 and changes nothing. On success it prints the operator checklist and what the move changes for new and reconnecting players. Both commands need a server at API version 50 or later.
- `backend set` to `cloud-run` refuses (`409 do_worlds_require_rollback`) if the game owns persistent or singleton worlds on Durable Objects; run `backend rollback-worlds` (API version 62 or later) instead. `backend rollback-worlds` acquires a game-level migration fence, optionally closes live DO rooms (`--close-live`), exports each DO world back to Firestore/GCS/Node chat, and flips placement to `cloud-run` atomically once every world succeeds (`--abort-migration` clears the lock after a partial failure).
- `backend set` takes no confirmation prompt: the reason is the audit record. A set moves new tickets at once, and live rooms stay on their current host until they end.

### Analytics Commands

```bash
rundot analytics queries
rundot analytics export retention_by_platform_rollup_v1 --game-id <id>
rundot analytics export retention_by_version_30d --game-id <id>
```

Use the published export to match the Creator Hub's counts and UTC cohort
dates. Its method is the first game start observed in the 90-day scan, with a
return to the same game on the specified UTC day. The cohort platform comes
from the first session. A return on any platform counts. The
`retention_by_platform_30d` key is the legacy live warehouse diagnostic and
can report different platform counts.

Use `retention_by_version_30d` to compare D1, D7, and D30 between game versions.
Each player counts in the version and platform of their first session. Check
`dN_below_floor` before you compare versions: it marks cohorts below 100 players.

## Usage Examples

### Example 1: Creating and Deploying a New Game

```bash
# Step 1: Login to RUN.world
rundot login

# Step 2: Start your game from a template
rundot init --template 2d-pixi my-game
# Prompts for any game details you did not pass as options
cd my-game
npm install

# Step 3: Build and deploy your game
npm run build
rundot deploy

# Step 4: Make it public (optional)
rundot game set-public
```

### Example 2: Deploying Updates

```bash
# Make changes to your game...
# Build your game to ./dist

# Deploy with a patch bump (1.0.0 → 1.0.1)
rundot deploy --bump patch

# Deploy with a minor bump (1.0.1 → 1.1.0)
rundot deploy --bump minor

# Deploy with a major bump (1.1.0 → 2.0.0)
rundot deploy --bump major

# Deploy and make public immediately
rundot deploy --bump minor --public
```

### Example 3: Typical Development Workflow

```bash
# Initial setup
rundot login
rundot init --template 2d-pixi my-game
cd my-game && npm install && npm run dev

# First deployment
npm run build
rundot deploy

# Iterate on your game...
# Build your changes

# Quick deploy (uses game.config.prod.json for all settings)
rundot deploy

# Check your game info
rundot game info

# View all versions
rundot game list-versions

# Check all your games
rundot list-games
```

### Example 4: Advanced Release Management

```bash
# Upload a build without updating releases
rundot game upload-build --bump patch

# Update the 'dev' release to point to the new version
rundot game update-release dev --version 1.0.2

# List all releases
rundot game list-releases

# Delete a custom release
rundot game delete-release beta
```

### Example 5: Team Collaboration

```bash
# Add editors to your game
rundot game add-editors "teammate@example.com"

# Add multiple editors
rundot game add-editors "dev1@example.com dev2@example.com"

# Remove an editor
rundot game remove-editors "former-teammate@example.com"
```

## Native pack commands (retired)

Native pack builds have been retired. The `pack preflight`, `pack submit`, and
`pack status` commands remain available to return a retirement error. They do
not compile, upload, or queue a build. Each command returns exit code 1.

With `--json`, stdout contains one error object and stderr is empty:

```json
{"code":"KINETIX_PACK_RETIRED","error":"Native pack builds have been retired."}
```

Without `--json`, the command writes the message to stderr. Existing command
options remain accepted. These commands do not require login, Git, Node.js,
or a game project.

The server pack routes keep their existing authorization and rate limits.
Authorized requests return HTTP 410 with the same error object and
`Cache-Control: no-store`. Unauthorized requests keep their authorization
errors.

Syncplay runtime APIs and published compiler exports remain unchanged. The
hosted pack build service is retired.


## Troubleshooting

### Common Issues

1. **Authentication token refresh or authentication errors**
   - `Refreshing authentication token...` is normal status output. `rundot` refreshes its short-lived authentication token automatically
   - Run `rundot login` if the refresh fails or authentication errors continue

2. **"Failed to upload file" error**
   - Check your internet connection
   - Ensure you're logged in with `rundot login`
   - Verify the game distribution folder exists and is not empty

3. **"Game dist folder does not exist" error**
   - Verify the path to your game's build folder is correct
   - Ensure you're using the full path or correct relative path
   - Check that the path in `game.config.prod.json` is correct if using auto-detection

4. **"Unable to load game config" error**
   - Make sure you're running the command from the directory containing `game.config.prod.json`
   - Run `rundot init` to create a new game config
   - Or use `rundot game configure` to update an existing config
   - Verify the `game.config.prod.json` file is valid JSON

5. **"Game not found" error**
   - Ensure you've created the game using `rundot init` first
   - Verify the game ID in `game.config.prod.json` is correct
   - Check if you have access to edit this game with `rundot list-games`

6. **"No changes detected in build folder" warning**
   - This means your build folder hasn't changed since the last deploy
   - Make sure you've rebuilt your game before deploying

7. **Version conflicts**
   - When deploying, the version must be higher than the current version
   - Use appropriate bump type (major, minor, patch)

8. **PATH not updated after installation (macOS/Linux)**
   - The installer automatically adds `~/.local/bin` to your PATH
   - You may need to reload your shell: `source ~/.bashrc` (or `~/.zshrc` for zsh)
   - Or simply open a new terminal window
   - To verify: run `echo $PATH` and check if `~/.local/bin` is listed
   - If you used a custom install directory, make sure it's in your PATH

9. **Marketing access and billing errors**
   - Owners and editors can prepare, generate, preview, and submit a campaign.
   - Only owners can pause, resume, cancel, extend, or change a campaign budget.
   - A specific `403` message is a server policy error. Follow that message.
   - A bare access error means the login has no owner or editor role for the game.

### Getting Help

- Check the command help: `rundot --help`
- Check specific command help: `rundot <command> --help` (e.g., `rundot login --help`, `rundot deploy --help`)
- Check game subcommand help: `rundot game <command> --help` (e.g., `rundot game info --help`)
- Review the error messages carefully - they often contain helpful information
- Make sure you're on the latest version by running `rundot update`
- Check the [GitHub releases](https://github.com/series-ai/rundot-cli-releases/releases) for changelogs and known issues

### Additional Tips

- **Always work from your project directory**: The CLI looks for `game.config.prod.json` in your current directory
- **Use `--help` liberally**: Every command has detailed help available with the `--help` flag
- **Keep the CLI updated**: Run `rundot update` regularly to get the latest features and bug fixes
- **Backup your game.config.prod.json**: Keep this file in version control for team collaboration

CSV includes `retention_queries` when a canonical batch exists. This field contains the full JSON batch array. It preserves each definition, count, state, and source receipt. CSV includes `retention_read_error` when a saved canonical result fails validation. This field keeps the error code and receipt.


## textGen init

Create a textGen spend config from the game project folder:

```sh
rundot textGen init
```

The command creates `rundot/textGen.config.json`. If the project uses the legacy
`.rundot/` folder, it writes there instead. The starter sets `dailyCreditCap` to
500000 and `perUserDailyCreditCap` to 10000. Edit the file to change the caps.
The command needs no login. It preserves an existing declaration in the RUN
folder, a legacy config file, or the base server config. It reports unreadable
config without changing it.

Deploy does not create AI service configs from SDK symbols or bundled code.
A source call to textGen can produce a warning when no config is declared.
The warning does not change service settings or budgets. Without an explicit
textGen config, the server default caps still apply. Undeclared imageGen,
audioGen, videoGen, spriteGen, and threeDGen services also use server default
caps. They do not need an automatically written declaration.


## Creator analytics reports

Use `rundot analytics queries --json` to read the report definitions. Use
`rundot analytics export QUERY --format json --game-id ID` for version 2.
CSV remains the default. Use
`rundot analytics overview --game-id ID --output overview.html` for activity
charts. The report is a local file.

See the [creator CLI report guide](../analytics/knowledge/runbooks/creator-cli-reports.md).
