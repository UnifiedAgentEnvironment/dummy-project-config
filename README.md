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

The project declares its own command rules and selects the `contributor` profile globally. The saved choices include the Claude Code `git commit` rule and the `git merge` confirmation. The trusted `base` profile supplies saved hook and rule defaults. The `playwright` rule is registered at project root and applies project-wide. AI hooks follow the selected path. Review and save choices in Config when changing the Marketplace.

The project stores its instruction templates and settings sources under `.agentenv/agents/`. The `codex/` directory provides the bowling scorecard instructions in `AGENTS.md` and native settings in `config.toml`. The `claude-code/` directory provides a `CLAUDE.md` that imports the generated root `AGENTS.md`, plus a `settings.json`. Every apply merges these settings into the respective home after Marketplace defaults.

AgentEnv stores the Codex and Claude Code homes under `.agents/` in this configuration checkout and adds `/.agents/` to its local Git exclude file. Include this hidden directory when archiving the project with its runtime data.

Run `agentenv doctor` from the linked code checkout to check generated settings and hooks. With shell integration initialized, `agentenv workspace load` displays the registered workspace. Press Enter to apply it and switch into the code checkout.

AgentEnv 2.1 uses the existing `uae@v2` manifest and selection format. Apply refreshes sources and can use a verified local copy when a remote is unavailable. A missing required source stops Apply.

Once applied, open `../dummy-project-repo/frontend/` in a browser. The browser test suite and its commands are in that checkout's `playwright/` directory.

For distribution after the Marketplace repository is published, change its `type: local` source in `.agentenv/project.yaml` to its GitHub source and retain the same artefact and plugin selections.
