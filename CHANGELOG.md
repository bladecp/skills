# Changelog

All notable changes to BladeCP Agent Skills are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.4.2] - 2026-12-14

Cursor is now Grok Build.

### Changed

- The READMEs, the installation and troubleshooting guides, the security guide and the skills `bladecp` and `bladecp-servers` call the desktop app Grok Build, its name since November 30, 2026. The app still uses the `~/.cursor` folder, so the paths, the `.cursor-plugin` manifests and the install steps stay the same.
- The README artwork lists Claude Code, Codex, Grok Build, Antigravity and OpenCode.

### Added

- `skills.sh.json` groups the five skills on the repository page of skills.sh: start here, sites and servers, and AI and partners. It is not part of the plugin archive.

## [0.4.1] - 2026-12-12

Closing a server now says what actually happens to its data.

### Changed

- Skills `bladecp` and `bladecp-servers`: when the user asks to cancel or delete a server, the agent says what happens, as `explain_server_closing` of the BladeCP MCP now returns it. The server is suspended (at once or at the end of the paid period), its data is kept for 30 days and then deleted, and the cancellation can be undone in the BladeCP Hub during those 30 days. Deleting it now in the Hub is immediate and final. The skills no longer say that the BladeCP team gets in touch before anything is deleted.

## [0.4.0] - 2026-12-10

The BladeCP CLI 0.5.0 and the BladeCP MCP 0.5.0 bring GPU on demand, the AI models and the balance, and partners can resell both through WHMCS.

### Added

- This release also brings everything in 0.3.0, which was not published on its own: the new `bladecp-ai-models` skill and the fix for the scopes that `bladecp login` saves.
- Skill `bladecp-servers`: the ten new read-only tools of BladeCP MCP 0.5.0, now 24 in all: `list_gpu_catalog` and `list_ai_models` with live prices and no sign-in, and `list_gpu_machines`, `get_gpu_machine`, `list_gpu_ssh_keys`, `list_ai_keys`, `get_ai_usage`, `get_ai_limits`, `get_balance` and `list_balance_entries`. A new section runs GPU machines with the BladeCP CLI: catalog, create, hibernate, restore, reboot, delete, SSH keys and the balance.
- Skill `bladecp-ai-models`: reading and managing model keys, usage and the account budgets with `bladecp ai`. The agent leaves `bladecp ai keys create` to the user, because it prints the key text once.
- Skill `bladecp-partner`: GPU on demand and AI models sold to a partner's customers through WHMCS: the usage account, the customer's credit as the ceiling, the partner balance, the sale margin, what the partner sees in the Hub and the new webhook events, and the fifteen `bladecp partner usage` commands of the BladeCP CLI 0.5.0 (accounts, spend, machines, keys, settlements, catalog, partner balance, limits, suspend, reactivate, hibernate every machine and open the customer's panel). No command ends a usage account: it ends with the WHMCS service.

### Changed

- Skill `bladecp`: the BladeCP CLI and the BladeCP MCP read GPU machines, model keys, AI usage and the balance, and the CLI changes them only while actions that spend money are on in the Hub. Top-ups stay in the Hub. `bladecp login` saves twelve personal scopes (`gpu:read`, `ai:read` and `wallet:read` are new), plus `gpu:write` and `ai:write` with the switch on. `recommend_plan` now points to GPU on demand and the AI models.
- When the BladeCP CLI is not installed, the skills run `npx -y @bladecp/cli@0.5.0`.

## [0.3.0] - 2026-12-09

A new skill for the BladeCP AI models, and the base skill knows GPU on demand, the AI models and the prepaid balance.

### Added

- Skill `bladecp-ai-models`: write, run and fix code that calls the OpenAI-compatible BladeCP AI models. It covers the base URL, the model key (`bcp_ai_`) in `BLADECP_AI_KEY` and where the user creates it, a first call in curl, Python and Node.js, `max_tokens` and the `x-bladecp-max-tokens` header, the key cap, the account budget, the balance and the rate limits, every common error with what to do and models that leave the catalog. A call runs only when the user asks, and the agent never handles the key.
- Skill `bladecp`: GPU on demand, AI models and the prepaid balance, with their pages in the Hub and in the docs, the difference between a model key and a Customer API key, and what is true today: the BladeCP CLI, the BladeCP MCP and the Customer API do not manage GPU machines, model keys or the balance.

### Fixed

- `bladecp login` saves a key with nine personal scopes, not four: the skills now list `domains:write`, `wordpress:write`, `apps:read`, `apps:install` and `components:read` too.

## [0.2.2] - 2026-10-20

Ready for the plugin directories.

### Changed

- When the BladeCP CLI is not installed, the skills run the version they were tested with, `npx -y @bladecp/cli@0.4.3`, instead of an unpinned one.
- The Claude Code manifest has a display name, BladeCP.
- The partner skill says that a Stack Container always gets a web server, NGINX by default, and asks for Apache only when the user wants it.
- The skills know `explain_server_closing`, the new tool of BladeCP MCP 0.4.0: a request to delete or cancel the user's own server goes to the BladeCP Hub, on the page of the server, without asking which server, and a product recommendation names no plans or prices.

## [0.2.1] - 2026-10-20

Fixes from six test rounds of the plugin in Claude Code: the skills sign in first, answer from BladeCP data and stop guessing.

### Changed

- Access starts with the BladeCP sign-in of the MCP, with an API key as the alternative; in Cursor, the Add to Cursor button comes first.
- The skills run the installed `bladecp` and fall back to `npx` only when it is missing.
- The WordPress commands on the user's own server no longer ask for `--external-id`; only a partner key adds it (BladeCP CLI 0.4.1 or later).
- The base skill names the whole product line: Stack Container, Edge Cloud, Hyper Cloud, Quantum Steel and Vibe.

### Fixed

- Counts come from the tools: `list_servers` hides deleted servers and gives a `summary`, a count of a subset takes only the rows that match, and CLI counts come from `jq`.
- A status is not usage, a missing measurement covers only the servers queried, missing plan limits are not equal limits, and a related event is not a cause.
- Identifiers stay whole, and answers follow the user's language, also passed to the tools as `locale`.
- Where email goes after pointing the domain follows the MX records, with the BladeCP nameservers or with only an A record.
- What a migration brings is described as the docs say: MySQL and MariaDB databases (PostgreSQL coming soon), and the latest changes since the backup brought at approval.
- A blocked command no longer stops the flow or turns into a request to lift the agent's permissions, and a blocked `--help` leads to the command itself.
- After the user disconnects the app, the agent says so instead of switching on its own to the CLI's separate sign-in.
- To say what a tool returns, the agent calls it; for partner data, it runs the partner command and relays the real result.

## [0.2.0] - 2026-10-19

The skills now cover the whole Customer API through the BladeCP CLI 0.4.0, and the BladeCP MCP can be used by signing in with BladeCP, without a key.

### Added

- Skill `bladecp-partner`: for BladeCP partners operating their customers' services with the `bladecp partner` commands. It checks that the key is a partner key, covers the catalog, the customers' servers, BladeCP Vibe accounts, the marketplace, webhooks and partner migrations with `--json`, and sets the safety rules: read before writing, never suspend, cancel, delete, terminate or rotate a secret without the user's explicit request, and treat signing secrets and one-time sign-in links as credentials.
- Skill `bladecp-servers`: domains (`list`, `check`, `add`, `remove`), apps (`list`, `show`, `install`), WordPress (`status`, `dashboard`, `update core`, `update plugin`, `update theme`, `task`, with the `--external-id` they require) and the components catalog through the BladeCP CLI.
- Skill `bladecp`: routing for the new command groups, `bladecp api <path>` and `bladecp api list` for any Customer API route, how the BladeCP CLI answers agents (one JSON document, no questions with `--json`, short IDs), and the exit codes up to 11 with the `partner_only`, `ambiguous_id` and `update_required` errors.
- Skill `bladecp-migrate`: the offline check with `bladecp analyze` before migrating, and a pointer to `bladecp partner migrations` for partners.

### Changed

- The new commands need the BladeCP CLI 0.4.0 or later. With `--json`, a command that changes something runs without a question, so every skill sends a change only after the user asked for it.
- `bladecp-migrate` no longer says that Fast Deploy takes only WordPress sites: any site moves.
- The plugin manifests and marketplaces describe the partner skill and the new commands.
- The BladeCP MCP server can now be used by signing in with BladeCP, without a key: the READMEs, the guides and the skills describe the sign-in in place of the documentation-only mode, and list `recommend_plan` and `explain_migration` with the tools that work without signing in.

## [0.1.0] - 2026-10-17

First public release.

### Added

- Skill `bladecp`: what BladeCP offers developers, which tool fits each task, how to read the BladeCP Developers documentation, API keys and safety rules.
- Skill `bladecp-migrate`: migrating a cPanel full backup with the BladeCP CLI, from login to the private preview, with approval left to the user. The migration is complete once approved; pointing the domain is optional and relayed with the values BladeCP returns.
- Skill `bladecp-servers`: read-only inspection of account, servers, usage, domains and migrations through the BladeCP MCP, and troubleshooting of failed migrations.
- Plugin manifests and marketplaces for Claude Code, Codex, Cursor and Antigravity, plus a portable Agent Plugins manifest.
- BladeCP MCP server at `https://mcp.bladecp.com/mcp`, with the key read from `BLADECP_API_KEY` and a documentation-only mode without a key.
- Installation guides for Claude Code, Codex, Cursor, Antigravity CLI, OpenCode and other agents, plus security, troubleshooting, release and governance documentation.
- A deterministic release archive with `SHA256SUMS`, and public continuous integration for the skills, the manifests and the MCP configuration.
- MIT License.
