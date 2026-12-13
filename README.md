# Lane Five Bowling Scorecard — project config

This repository is the configuration half of the Lane Five demo. It connects a code checkout to the dummy Marketplace and declares the AgentEnv project paths, skills, plugin, environment values, instructions, arc42, ADRs, and OpenSpec state.

## Local setup

From this repository root, configure the local checkout with:

```sh
agentenv config . --target ../dummy-project-repo
```

The manifest selects the local Marketplace and the matching GitHub code repository. The optional `react` and `playwright` profiles are selected in `.agentenv/selections.yaml`. The config UI can be used to adjust the active hooks and apply the configuration. To apply without opening the UI, run:

```sh
agentenv apply . --target ../dummy-project-repo
```

Once applied, open `../dummy-project-repo/frontend/` in a browser. The browser test suite and its commands are in that checkout's `playwright/` directory.

For distribution after the Marketplace repository is published, change its `type: local` source in `project.yaml` to its GitHub source and retain the same artefact and plugin selections.
