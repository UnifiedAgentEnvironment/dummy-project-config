# Architecture Decision Records

## ADR-001: Keep the scorecard framework-free

- **Status:** Accepted
- **Context:** The example should be easy to inspect and run while demonstrating AgentEnv's frontend and Playwright scopes.
- **Decision:** Use semantic HTML, CSS, and native JavaScript modules without a frontend build system.
- **Consequences:** The app starts from a static file server. UI and scoring logic remain separate source files, and browser testing needs only a small local server.

## ADR-002: Keep project configuration separate from code

- **Status:** Accepted
- **Context:** The example demonstrates a configuration repository applying shared settings to a code repository.
- **Decision:** Store `.agentenv/project.yaml`, OpenSpec, ADRs, arc42, and project instructions in `dummy-project-config`; store the app and Playwright suite in `dummy-project-repo`.
- **Consequences:** Local demo paths are relative to the config repo. A published version can switch these declarations to GitHub sources.
