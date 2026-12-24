# Tracker Plugin

The official agent plugin for [3J Tracker](https://3jtech.app), an AI-native issue and roadmap tracker. It connects Codex, Claude Code, and Google Antigravity to Tracker's MCP server and adds shared skills: `ai-sdlc` for projects that run in AI SDLC mode (any MCP-capable coding agent can follow it), and `tracker-workflows`, which teaches the agent how to use Tracker safely (identity-first reads, duplicate-safe creation, native test management, exact-head merge gates).

This plugin only ever talks to Tracker's production MCP endpoint:

```
https://mcp-tracker.3jtech.app/mcp
```

There is no configuration flag or environment variable to point it elsewhere, and it carries no embedded credentials. Every host authenticates with its own native MCP OAuth flow — you sign in through your browser the first time you use a Tracker tool, and the host manages your session from then on.

## Supported hosts

| Host | Manifest | MCP config |
|---|---|---|
| [Codex CLI](https://developers.openai.com/codex) | `.codex-plugin/plugin.json` | `.mcp.json` (shared with Claude Code) |
| [Claude Code](https://code.claude.com) | `.claude-plugin/plugin.json` | `.mcp.json` |
| [Google Antigravity](https://antigravity.google) | `plugin.json` | `mcp_config.json` |

All three hosts also load the shared skills at `skills/tracker-workflows/SKILL.md` and `skills/ai-sdlc/SKILL.md`, written to the open [Agent Skills](https://agentskills.io) standard.

## Installation

### Codex CLI

```
codex plugin marketplace add 3j-technologies/tracker-plugin
codex plugin add tracker@tracker-plugin
```

The marketplace name (`tracker-plugin`) is taken from the repository name; `codex plugin marketplace list` shows it once added.

### Claude Code

```
claude plugin marketplace add 3j-technologies/tracker-plugin
claude plugin install tracker@tracker-plugin
```

(The same commands work as `/plugin marketplace add ...` and `/plugin install ...` inside an interactive session.)

### Google Antigravity

The Antigravity CLI currently installs plugins from a local path only — there is no `owner/repo` shorthand. Clone the repository, then stage it:

```
git clone https://github.com/3j-technologies/tracker-plugin.git
agy plugin install ./tracker-plugin
```

## Authentication

The first time you use a Tracker tool, your host will open a browser window for you to sign in to your 3J Tracker workspace. This is the host's own native MCP OAuth flow — the plugin does not ask for, store, or transmit any API key, session credential, or password, and there is no plugin setting for a custom server address. If your host ever asks you to paste a credential instead of opening a browser, stop and check that you're installing from this repository.

When you sign in, Tracker registers your host app (for example "Claude Code") as an agent that you own and that acts for you, within your own permissions. Tracker's activity log then shows changes as "Claude Code" acting for you, while comments and work items it writes stay yours. You can see and revoke each app in Tracker under **Account → Personal access tokens → Agent access** without signing yourself out, and a workspace admin can suspend an app's access at once. A sign-in made before this change is a personal access token instead, listed under **Account → Personal access tokens**.

## Usage

Once installed and signed in, just ask your agent to work with Tracker in natural language, for example:

- "What's the status of TRK-2416?"
- "Create a roadmap for the Q3 onboarding rework."
- "Run the test plan for the attachments feature and record the results."

The bundled skill (`skills/tracker-workflows/SKILL.md`) guides the agent to resolve your identity and workspace vocabulary first, avoid creating duplicate tickets, hold feature and bug tickets to a consistent content standard, turn acceptance criteria into native test cases and test plans instead of ad-hoc ticket types, and treat destructive actions (deletes, bulk mutations, irreversible transitions) as requiring your explicit confirmation.

## Updating

- **Codex CLI**: `codex plugin marketplace upgrade tracker-plugin`, then `codex plugin add tracker@tracker-plugin` to pull the refreshed version.
- **Claude Code**: `claude plugin update tracker` (or `/plugin update tracker` interactively).
- **Antigravity**: `git pull` in your clone, then re-run `agy plugin install ./tracker-plugin` to re-stage it. Antigravity has no separate plugin-update command.

## Uninstalling

- **Codex CLI**: `codex plugin remove tracker@tracker-plugin`.
- **Claude Code**: `claude plugin uninstall tracker@tracker-plugin` (or `/plugin uninstall tracker` interactively).
- **Antigravity**: `agy plugin uninstall tracker`, then remove the cloned directory if you no longer want it locally.

Uninstalling removes the plugin's manifests and skill from your host; it does not affect your Tracker workspace or any data in it. To revoke the app's access itself, revoke it in 3J Tracker under **Account → Personal access tokens → Agent access** (an older sign-in is listed under **Personal access tokens** on the same page).

## Validation

`scripts/validate_plugin.py` is a deterministic, dependency-free check that every JSON file in this repository parses, that every host's MCP config points at the exact production URL above, that no forbidden strings (non-production hosts, local paths, auth headers, tokens, API keys) appear anywhere in the tree, that the shared skills have valid frontmatter, that `ai-sdlc` keeps its mode, accept and untrusted-text rules, that `tracker-workflows` encodes the required ticket-content and acceptance-criteria-derived native test guidance, and that the plugin version stays in parity across hosts and the marketplace entry:

```
python3 scripts/validate_plugin.py
```

Run it with `--selftest` to prove those content and version-parity checks actually catch a regression (mutated text, mismatched versions), not just pass trivially on already-correct input:

```
python3 scripts/validate_plugin.py --selftest
```

## License

MIT — see [LICENSE](LICENSE).

## Candidate workspace and UI behavior

The bundled workflow guidance supports servers that advertise an explicitly
consented workspace set through `contexts`. A capable host binds each call with
the advertised `tracker_workspace` argument or request `_meta["tracker/workspace"]`;
switching does not alter other conversations
or authorize new workspaces. Older single-workspace grants retain their original
scope. Discover the connected server's supported schema before using this flow.

This companion keeps its fixed production endpoint and existing Antigravity
manifest. Its Codex component paths use root-relative `./` prefixes, as required by
[OpenAI packaging guidance](https://developers.openai.com/plugins/build/plugins).
The monorepo `plugins/tracker` candidate provides the portable Agent Plugins
adapter and MCP UI delivery configuration. This repository's root `plugin.json`
remains the Antigravity adapter intentionally.

No verified registered ChatGPT technical app ID is available in this candidate;
there is no fabricated `.app.json` mapping. MCP wiring and manifest validation do
not establish ChatGPT installation or inline/fullscreen acceptance. Those require
the authorized registered connection and an actual host acceptance run.
