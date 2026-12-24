# Lane Five Bowling Scorecard — project config

This repository is the configuration half of the Lane Five demo. It connects a code checkout to the dummy Marketplace and declares the AgentEnv project paths, skills, plugin, environment values, instructions, arc42, ADRs, and OpenSpec state.

## Local setup

From this repository root, configure the local checkout with:

```sh
agentenv config . --target ../dummy-project-repo
```

The V2 manifest at `.agentenv/project.yaml` selects the local Marketplace and the matching GitHub code repository. AgentEnv and trust are explicitly enabled for the demo Marketplace. The `react` and `playwright` profiles are selected at their paths. Saved hook and rule choices live in `.agentenv/selections.yaml`; the Config UI can adjust them. To apply without opening the UI, run:

```sh
agentenv apply . --target ../dummy-project-repo
```

The project declares its own command rules and selects the `contributor` profile globally. The saved choices include the Claude Code `git commit` rule and the `git merge` confirmation. The trusted `base` profile supplies saved hook and rule defaults. The `playwright` rule is registered at project root and applies project-wide. Marketplace hooks are selected globally at `/` and apply project-wide. The path-selected profiles provide instructions and any selected command rules. Review and save choices in Config when changing the Marketplace.

Edit shared instructions under **Path Configuration → / (global) → Instructions**, and path-specific instructions under the corresponding path. The shared template is `.agentenv/agents/AGENTS.md` and scoped templates are under `.agentenv/agents/paths/<project-path>/AGENTS.md`. Both Codex and Claude Code use the generated `AGENTS.md` in the checkout. Claude Code must support direct AGENTS.md loading. Configure MCP servers globally under **Path Configuration → / (global) → MCP Servers**. Additional project context lives in `docs/project`.

AgentEnv stores native runtime data under `.agentenv/.homedirs/` and ownership records under `.agentenv/.states/` in this configuration checkout. Apply excludes both directories locally from Git and writes native settings to the code checkout's `.codex/` and `.claude/` directories.

Apply reconciles selected plugins in the target's native project configuration.
Native skills and Marketplace metadata stay at their existing paths.

## Upgrading an existing workspace

AgentEnv checks registered workspaces after an upgrade and asks before moving
legacy storage, backing up managed native settings, and
reapplying the project configuration. Declining leaves the workspace unchanged.
The migration preserves credentials and session data and retains backups of
legacy settings. Conflicting destinations require review.

To inspect or run the migration for this workspace manually, use

```sh
agentenv workspace migrate . --dry-run
agentenv workspace migrate .
```

An upgrade from an older bundled installer may require the manual command once.
An interrupted migration can be retried with the same command. Previous homes
under `.agents/` remain untouched.

Run `agentenv doctor` from the linked code checkout to check generated settings and hooks. With shell integration initialized, `agentenv workspace load` displays the registered workspace. After any required migration, press Enter to apply it and switch into the code checkout.

The manifest and selections use the `uae@v2` contract. Apply refreshes sources and can use a verified local copy when a remote is unavailable. A missing required source stops Apply.

Once applied, open `../dummy-project-repo/frontend/` in a browser. The browser test suite and its commands are in that checkout's `playwright/` directory.

For distribution after the Marketplace repository is published, change its `type: local` source in `.agentenv/project.yaml` to its GitHub source and retain the same artefact and plugin selections.

## Repository path placeholders

`<AGENTENV_CONFIG_PATH>` resolves to the canonical absolute path of this
configuration repository. `<AGENTENV_CODE_PATH>` resolves to the canonical
absolute path of the code checkout. In Single Repository both names resolve to
the same directory.

The shared `AGENTS.md` template uses both placeholders. AgentEnv expands
placeholders in managed Markdown, JSON and TOML outputs. The isolated agent
homes receive the resolved repository paths automatically. See the
[framework contract](https://github.com/UnifiedAgentEnvironment/framework/blob/main/docs/PROJECT-CONFIGURATION.md#repository-path-placeholders).

## MCP and agent settings

The global MCP list accepts stdio and HTTP servers. It also shows servers
provided by selected plugins and profiles. Configure profile selections in
Config and use the Marketplace editor to maintain profile definitions.
Use Space to toggle servers, including individual plugin servers. The editor
supports environment and header pairs and an OAuth submenu. Use F5/F6 to
reorder project definitions. Its Permissions submenu accepts space-separated
allow and deny tool names, plus Codex's default approval mode.
No example MCP server is included in this repository. See the
[MCP configuration contract](https://github.com/UnifiedAgentEnvironment/framework/blob/main/docs/PROJECT-CONFIGURATION.md#mcp-servers)
for fields and activation rules.

AgentEnv manages sandbox and approval defaults in its isolated agent homes.
Apply generates `.mcp.json` for Claude Code and MCP entries in
`.codex/config.toml` for Codex in the code checkout. Start with
`agentenv start codex` or `agentenv start claude` after applying.
Personal agent homes remain untouched. Native workspace trust and
administrator policies still apply.
