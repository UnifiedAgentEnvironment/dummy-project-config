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

The shared instruction template is `.agentenv/agents/AGENTS.md`. Both Codex and Claude Code use the generated `AGENTS.md` in the checkout. Claude Code must support direct AGENTS.md loading. Native settings remain in `codex/config.toml` and `claude-code/settings.json` and merge after Marketplace defaults. Additional project context lives in `docs/project`.

AgentEnv stores the Codex and Claude Code homes under `.agenthome/` in this configuration checkout and adds `/.agenthome/` to its local Git exclude file. Include this hidden directory when archiving the project with its runtime data.

Apply creates fresh homes in `.agenthome/` and reconciles selected plugins.
Previous homes under `.agents/` remain untouched. Native skills and
Marketplace metadata stay at their existing paths.

Run `agentenv doctor` from the linked code checkout to check generated settings and hooks. With shell integration initialized, `agentenv workspace load` displays the registered workspace. Press Enter to apply it and switch into the code checkout.

AgentEnv 2.1 uses the existing `uae@v2` manifest and selection format. Apply refreshes sources and can use a verified local copy when a remote is unavailable. A missing required source stops Apply.

Once applied, open `../dummy-project-repo/frontend/` in a browser. The browser test suite and its commands are in that checkout's `playwright/` directory.

For distribution after the Marketplace repository is published, change its `type: local` source in `.agentenv/project.yaml` to its GitHub source and retain the same artefact and plugin selections.

## Repository path placeholders

`<AGENTENV_CONFIG_PATH>` resolves to the canonical absolute path of this
configuration repository. `<AGENTENV_CODE_PATH>` resolves to the canonical
absolute path of the code checkout. In Single Repository both names resolve to
the same directory.

The shared `AGENTS.md` template uses both placeholders. The Codex
`config.toml` uses them as `projects` keys, and Claude Code's `settings.json`
uses the configuration path in `additionalDirectories`. Apply expands the
placeholders in managed Markdown, JSON and TOML outputs, including keys and
values, with format-appropriate escaping. The templates remain unchanged.
See the [framework contract](https://github.com/UnifiedAgentEnvironment/framework/blob/main/docs/PROJECT-CONFIGURATION.md#repository-path-placeholders).
