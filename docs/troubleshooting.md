# Troubleshooting

## The BladeCP MCP server

| Symptom | What to check |
| --- | --- |
| An account tool answers with a sign-in request or `401` | No key reached the server and you have not signed in with BladeCP. In an agent that supports MCP sign-in, such as Claude Code, allow the BladeCP sign-in that opens in your browser, then ask again. Otherwise, set `BLADECP_API_KEY` in the environment where the agent starts and start a new session. In Codex, Grok Build and Antigravity CLI, the plugin's server never carries the key: add the entry described in [Installation](installation.md) for that agent. In OpenCode, `"oauth": false` turns the sign-in off, so the account tools need the key. |
| The account tools answer with an authentication error although a key is set | The key expired or was revoked. Create a new key in the Hub and update the variable. In Antigravity CLI, run `agy mcp add` again with the new key. |
| An account tool answers `403` with `insufficient_scope` | The key lacks a scope. Ask the agent to run `get_account` to see the scopes in use, then create a key with the scope the task needs. |
| No `bladecp` server at all | The plugin is not installed or is disabled, or the MCP entry is missing. Install it again. Meanwhile, the agent can use the BladeCP CLI read commands with `--json`. |
| Documentation tools appear twice | Two servers point to the BladeCP MCP. In Grok Build, turn off the plugin's `bladecp` server in **Customize**. In Antigravity CLI this is expected when you added `bladecp-account`. |
| The connection times out | Check that the machine can reach `mcp.bladecp.com` over HTTPS, including through any proxy or firewall. |

## Installation

| Agent | Symptom | What to check |
| --- | --- | --- |
| Claude Code | `claude plugin install` cannot find the plugin | Add the marketplace first with `claude plugin marketplace add bladecp/skills`, then install with the full id, `bladecp@bladecp`. |
| Claude Code | The skills do not appear in the current session | Run `/reload-plugins`, or start a new session. |
| Claude Code | The key changed but the tools did not | Claude Code reads the variable at startup. Start a new session. |
| Codex | The plugin is not listed | Run `codex plugin marketplace list` to confirm the `bladecp` marketplace, then `codex plugin add bladecp@bladecp`. |
| Codex | The account tools do not appear | Confirm the `[mcp_servers.bladecp]` entry in `~/.codex/config.toml` with `codex mcp list`, and that the variable is set before Codex starts. |
| Grok Build | **From GitHub Repository** does not find a plugin | Use the repository address `https://github.com/bladecp/skills`. The repository provides `.cursor-plugin/marketplace.json`. |
| Grok Build | A local copy does not load | The folder must be `~/.cursor/plugins/local/bladecp`, not a symbolic link to another location. Run **Developer: Reload Window**. On Teams and Enterprise, local plugin imports may be turned off by an administrator. |
| Grok Build | The account tools do not appear | Open Grok Build from a terminal where `BLADECP_API_KEY` is exported, so the process can read `${env:BLADECP_API_KEY}`. |
| Antigravity CLI | `agy plugin list` shows no MCP server | Update to the latest release of the plugin, which ships `mcp_config.json`. |
| OpenCode | `opencode debug skill` does not list the skills | Each skill must be a folder with `SKILL.md` directly under `~/.config/opencode/skills/`, for example `~/.config/opencode/skills/bladecp/SKILL.md`. |

## The BladeCP CLI

| Symptom | What to check |
| --- | --- |
| `npx` is missing | Install Node.js 20 or later. |
| `bladecp whoami --json` exits with code 3 | You are not signed in. Run `bladecp login` in your own terminal. |
| The browser does not open on `bladecp login` | Run `bladecp login --no-browser` and open the address it prints on the same computer. |
| A migration stops with exit code 10 | BladeCP is waiting for you, for example to confirm the domain. The skill `bladecp-migrate` explains the next step. |
| A command is unknown, such as `bladecp domains` or `bladecp partner` | The CLI is older than 0.4.0. Run `bladecp update`, or use `npx -y @bladecp/cli@0.5.0`. |
| A command exits with code 11 (`update_required`) | BladeCP no longer accepts this CLI version. Update it as above. |
| A partner command exits with code 4 (`partner_only`) | The key in use is not a partner key. Set `BLADECP_API_KEY` to a partner key, created in the partner area of the Hub, and start a new session. |
| A GPU or model key command stops with `spend_actions_disabled` | Actions that spend money are off. Turn them on in the BladeCP Hub, under API keys, then run `bladecp login` again. |
| A GPU command stops with `insufficient_balance` or `wallet_required` | The balance does not cover the machine; the error says how much is missing. Top up in the BladeCP Hub; the CLI never tops up. |
| A call to the AI models answers `401 invalid_api_key` | The key is not a model key, or it was revoked. The AI models take only a model key (`bcp_ai_`), created in the BladeCP Hub under AI models, in `BLADECP_AI_KEY`; `BLADECP_API_KEY` does not open them. |
| A call to the AI models answers `402` or `429` with `insufficient_quota` | The balance (`402`), a key cap or the account budget (`429`) does not pay for the request. Top up or raise the limit in the BladeCP Hub; retrying does not help. See [Errors and limits](https://developers.bladecp.com/ai-models/errors-and-limits). |
| A command exits with code 4 (`insufficient_scope`) | The key lacks the permission for that action. `bladecp whoami --json` shows its scopes and `bladecp api list --json` the scopes of each route. |

For the complete CLI behavior, see the [BladeCP CLI documentation](https://developers.bladecp.com/cli).

## Get help

Open an issue with the agent, its version, the plugin version and the sanitized error message. Never include an API key. For vulnerabilities, follow [SECURITY.md](../SECURITY.md).
