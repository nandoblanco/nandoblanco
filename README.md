# Fernando Blanco

I've been vibe coding since the 90s, its just faster now.

I wrote my first code in notepad by dissecting AngelFire free pages - I now have 20+ years of professional experience and still love what I do.

My primary focus right now is custom CMS implementations and automating anything I find too tedious to do manually.

I also recently switched from VSCode Copilot to OpenCode CLI (inside VSCode, plus some OpenCode Desktop when I'm feeling fancy) and it's been amazing...

I'm constantly updating my workflow and came up with a few helpers I'd like to share. Check them out below, all feedback is welcomed!

## OpenCode plugins

These plugins support **OpenCode Desktop and the TUI**, with Desktop panels and terminal popups. Browsing, searching, managing local data in Memory, Search, Backup, and Token Audit, and checking balances in Usage Balance do not make LLM calls. Memory downloads its embedding model on first use, then runs inference locally on your CPU; manual session handoff in Token Audit uses model tokens. Relay Orchestration coordinates configured models when you invoke `/relay`, while its status and audit panels run locally without a model turn.

| Plugin                                                  | What it does                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| :------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[opencode-local-memory][local-memory]**               | **Persistent memory with a Desktop and TUI Manager** (`/memory`). Stores facts and session checkpoints as local Markdown and searches with local `all-MiniLM-L6-v2` CPU embeddings. Validates topic writes, reuses exact same-scope facts, provides advisory overlap warnings, and includes a read-only integrity audit. Add, edit, delete, pin core memories, import sessions, and filter results from the Manager. Desktop: `Ctrl+Shift+M` opens or focuses the panel; `Ctrl+Alt+M` toggles it. |
| **[opencode-local-search][local-search]**               | **Replaces OpenCode Desktop's built-in session search**, including its titlebar, vertical-tabs, Home, and Search sessions dialog entry points. Searches local conversation titles, messages, tool calls, shell output, and file paths with multi-term AND ranking, `"exact phrase"`, `/regex/i`, `~fuzzy`, typo fallback, and inline filters. Results include previews, navigation to matched messages, and `Copy ID` / `Copy link` (`opencode://session/<id>`) controls in Desktop and TUI (`Ctrl+Y` / `Ctrl+Shift+Y`) that preserve archive state. Also adds `/search` in the TUI while preserving `/sessions`. Desktop: `Ctrl+Shift+F` opens or focuses the panel; `Ctrl+Alt+F` toggles it. |
| **[opencode-local-backup][local-backup]**               | **Automatic pre-edit file backups with a Desktop and TUI Manager** (`/backups`, `/restore`). Captures files through `execute.before` for `edit`, `write`, `patch`, `apply_patch`, and `multiedit`, resolves `<project-root>/.backups/`, and supports workspace discovery and configurable retention (`0` = never). Browse snapshots, filter results, preview unified diffs, and restore validated snapshots with an automatic pre-restore safety backup. Includes `backup_list` and `backup_restore` agent tools. Desktop: `Ctrl+Shift+B` opens or focuses the panel; `Ctrl+Alt+B` toggles it.                         |
| **[opencode-token-audit][token-audit]**               | **Token auditing by project folder, model, or tag, plus manual session handoff** (`/tokens`, `/handoff`). Find which projects consume the most tokens, sort the largest sessions, and inspect input, output, reasoning, and cache activity, including OpenCode 2.4.5 split `session_part` rows, compaction/revert context resets, and failed-step filtering. Compare exact per-model totals and grouped tagged sessions in Desktop's `Per Model` and `Per Tag` views, with last-used dates and session drill-down. Model-context status helps identify when a conversation is getting full; handoff preserves structured working state, `opencode://session/<id>` predecessor links, and linked-history access for continuing in a fresh session. Preparation uses model tokens, and savings are not guaranteed. Desktop: `Ctrl+Shift+Y` opens Token Audit. |
| **[opencode-relay-orchestration][relay-orchestration]** | **Multi-model brainstorm, plan, build, verify, and review orchestration** (`/relay`, `/relay-configure`, `/relay-status`, `/relay-retry`, `/relay-edit-check`, `/relay-audit`). Coordinates dedicated `planner`, `builder`, `reviewer`, and read-only `explorer` models with brainstorm-first alignment, revision-bound human approval gates (`relay.approve`, `relay.signoff`, `relay.verify`, `relay.configure`), structural `allowedPaths` file-scope guards, plugin-verified changed-file manifests, pragmatic/strict review modes, inactivity watchdogs, automatic parent-chat stop/recovery alerts, automated command and Playwright verification with SHA-256 screenshot hashing, editable checks with repo-relative working directories, and redacted Markdown audit reports with `opencode://session/<id>` links across TUI, Desktop, and Mobile chat. Failed role executions can fall back once to the current chat selection or captured starting model with explicit switch/stop notices, while content-policy refusals, permission denials, and cancelled siblings stop cleanly without switching models. `/relay --session-model` recovers a draft and `/relay-resume` continues a failed worker stage in its existing session without changing saved roles. |
| **[opencode-usage-balance][usage-balance]** | **Live provider balances and subscription quotas** (`/usage`, standalone CLI). Prepaid credit adapters for OpenRouter and DeepSeek, any JSON quota or balance endpoint, the `usage-api` adapter for per-key usage endpoints with model breakdowns, automatic Claude, Codex, and GitHub Copilot quota discovery from local sign-ins, and account cards in the `/usage` TUI modal, the Desktop panel and header pills, and the CLI. Provider-neutral documentation with a compatibility guide. |

Install plugins from npm with OpenCode's plugin CLI:

```sh
opencode plugin add @nandoblanco/opencode-local-memory
opencode plugin add @nandoblanco/opencode-local-search
opencode plugin add @nandoblanco/opencode-local-backup
opencode plugin add @nandoblanco/opencode-token-audit
opencode plugin add @nandoblanco/opencode-relay-orchestration
opencode plugin add @nandoblanco/opencode-usage-balance
```

Or add the packages you want to `~/.config/opencode/opencode.jsonc`. A single entry per package loads its server, TUI, and Desktop support:

```json
{
	"$schema": "https://opencode.ai/config.json",
	"plugins": [
		"@nandoblanco/opencode-local-memory",
		"@nandoblanco/opencode-local-search",
		"@nandoblanco/opencode-local-backup",
		"@nandoblanco/opencode-token-audit",
		"@nandoblanco/opencode-relay-orchestration",
		"@nandoblanco/opencode-usage-balance"
	]
}
```

Desktop Managers stay open as side panels during a session and use a dialog when no session is active. No separate `cli.json` plugin entries are needed for this setup.

Token Audit is available on npm as `@nandoblanco/opencode-token-audit`, starting with version `0.1.4`. Source and release notes are in [its GitHub repository][token-audit].

In Token Audit, prompt-cache countdown alerts are off by default; see the [Token Audit README][token-audit] for configuration and verification limits. The `/tokens` and `/handoff` commands and `Ctrl+Shift+Y` shortcut are unchanged. Relay Orchestration stays inactive until you run `/relay-configure` or `/relay <task>`; see the [Relay Orchestration README][relay-orchestration] for role setup and verification checks. Usage Balance discovers Claude, Codex, and GitHub Copilot quotas with no configuration; key-based providers are set in `~/.config/opencode/usage-providers.json`, documented in the [Usage Balance README][usage-balance].

## Agent skills

Portable [Agent Skills](https://agentskills.io) with standalone Node.js runners that work in OpenCode, Claude Code, Codex, Cursor, or directly from the terminal.

| Skill                        | What it does                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| :--------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[ui-audit][ui-audit]** | **Read-only Playwright frontend quality and accessibility auditor.** Crawls up to 30 same-origin pages (or audits a single page or local `file://` file) at desktop (`1440px`) and mobile (`375px`), runs WCAG 2.0/2.1/2.2 A/AA/AAA axe-core, captures Playwright `ariaSnapshot()` accessibility trees, walks keyboard Tab focus, detects overflow, clipping, broken images, runtime errors, and design drift, and writes annotated screenshots, `report.md`, a self-contained `report.html`, and automatic recheck diffs. |
| **[ui-fix-loop][ui-fix-loop]**   | **Playwright test, inspect, fix, and retest workflow for targeted UI changes.** The agent runs a single-pass verifier in a fresh Chromium context per viewport width to catch console/HTTP errors, horizontal overflow, clipped text and form values, and leaked runtime values (`undefined`, `NaN`, `[object Object]`), with declarative `--steps` interaction assertions, `--fault` network injection (`500`, `abort`, `malformed`, `empty`, `hang`, `slow:<ms>`), optional `--a11y` WCAG AAA checks, and `--ref` side-by-side mockup comparison sheets.                    |
| **[video-report][video-report]** | **TikTok and YouTube video or channel report generator.** Uses a zero-dependency Node.js runner wrapping `yt-dlp` and `ffmpeg` to preview channels (`--list-only`, `--limit`, `--match`), pull cleaned timestamped transcripts (with optional local `faster-whisper` fallback via `uv`), extract full-resolution keyframes and 5x3 contact sheets into a resumable `manifest.json`, and compile per-video and consolidated Markdown reports with embedded screenshots and verbatim on-screen code, CSS, formulas, or data. |

Install a skill with the Agent Skills CLI (for `ui-audit` and `ui-fix-loop`, also run `npm install && npm run setup` inside the installed skill folder):

```sh
npx skills add nandoblanco/skill-ui-audit
npx skills add nandoblanco/skill-ui-fix-loop
npx skills add nandoblanco/skill-video-report
```

The `ui-audit` and `ui-fix-loop` Playwright runners require Node.js 22.20+ and are also published on npm for standalone use as `@nandoblanco/ui-audit` (`1.1.0`) and `@nandoblanco/ui-fix-loop` (`1.1.0`) (earlier package names: `@nandoblanco/site-audit` and `@nandoblanco/verify-ui`); run `npx playwright install chromium` after installing either runner. `video-report` requires Node.js 22+, `yt-dlp`, and `ffmpeg`/`ffprobe` (plus optional `uv` for `--whisper`). See each skill's README for its runner command.

## VS Code extensions

Published on the [VS Code Marketplace][vscode-marketplace] and open-sourced on GitHub.

Localhost Opener's browser and split-preview right-click actions stay together in a shared utility section, separate from VS Code's built-in navigation commands. Toolbar buttons and shortcuts are unchanged.

| Extension                                                                     | What it does                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| :---------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **[Localhost Opener][localhost-opener]** ([Marketplace][localhost-opener-mp]) | **Local web server URL mapper and live-reloading split preview** for MAMP, XAMPP, WampServer, Laragon, and Apache/Nginx. Maps files to `http://localhost/...` URLs via longest-prefix document root matching (`localhostOpener.addRoot` native folder picker), launches them in your browser with one click from the Activity Bar (`Ctrl+Alt+O`), and opens VS Code's Integrated Browser in a side split (`Ctrl+Alt+L`) that automatically hard-reloads past the HTTP cache whenever you save any mapped `.html`, `.css`, `.js`, or `.php` file.                                                                                                              |
| **[Wrike Tasks][wrike-tasks]** ([Marketplace][wrike-tasks-mp])                | **Wrike REST API v4 task manager** that brings your assigned queue directly into VS Code. Features a split Activity Bar (`Recent & Starred (20)` and `Clients` with ancestor folder resolution across `parentIds` and `superParentIds`), task and client starring, stem- and typo-tolerant fuzzy search, custom workflow status updates, a comment composer with `@mention` autocomplete, manual time logging and a live Status Bar stopwatch timer (`POST /tasks/{id}/timelogs`), one-click `Copy in Markdown` export (metadata, logged time, description, and comment thread), and OAuth 2.0 (Google/SSO) + Permanent Token auth stored in the OS keychain. |

Install from the Marketplace or with one command:

```sh
code --install-extension nandoBlanco.localhost-opener
code --install-extension nandoBlanco.wrike-tasks
```

## Self-hosted tools

Standalone utilities you can run locally or on a VPS.

| Tool                                       | What it does                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| :----------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[tiktok-to-youtube][tiktok-to-youtube]** | **Self-hosted web queue that turns TikTok video links into YouTube Shorts.** Runs locally or on a Linux VPS behind Tailscale Serve, Caddy, or Nginx with loopback-only binding, fragment-key session auth, a persistent SQLite queue, duplicate URL and video ID protection, Shorts duration and aspect-ratio checks, bundled `imageio-ffmpeg` H.264/AAC MP4 conversion, caption/creator-credit preservation, resumable YouTube Data API v3 uploads, and optional `cookies.txt` / proxy support for VPS hosts. |

## Stack

- **Languages & runtimes:** JavaScript, TypeScript, Bun, Node.js, PHP, Python, PowerShell, SQL
- **CMS & web:** Velocity/VTL, REST Web Services API, accessible HTML/CSS (WCAG AA/AAA), Playwright
- **Agent tooling:** OpenCode V2 server, TUI, and Desktop plugins (`@opentui/core`, `@opentui/solid`, `@opencode/plugin`), local ONNX embeddings, custom agent skills

[vscode-marketplace]: https://marketplace.visualstudio.com/publishers/nandoBlanco
[localhost-opener]: https://github.com/nandoblanco/vscode-localhost-opener
[localhost-opener-mp]: https://marketplace.visualstudio.com/items?itemName=nandoBlanco.localhost-opener
[wrike-tasks]: https://github.com/nandoblanco/vscode-wrike-tasks
[wrike-tasks-mp]: https://marketplace.visualstudio.com/items?itemName=nandoBlanco.wrike-tasks
[local-memory]: https://github.com/nandoblanco/opencode-local-memory
[local-search]: https://github.com/nandoblanco/opencode-local-search
[local-backup]: https://github.com/nandoblanco/opencode-local-backup
[token-audit]: https://github.com/nandoblanco/opencode-token-audit
[relay-orchestration]: https://github.com/nandoblanco/opencode-relay-orchestration
[usage-balance]: https://github.com/nandoblanco/opencode-usage-balance
[ui-audit]: https://github.com/nandoblanco/skill-ui-audit
[ui-fix-loop]: https://github.com/nandoblanco/skill-ui-fix-loop
[video-report]: https://github.com/nandoblanco/skill-video-report
[tiktok-to-youtube]: https://github.com/nandoblanco/tiktok-to-youtube
