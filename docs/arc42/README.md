# arc42 — Lane Five Bowling Scorecard

## 1. Introduction and goals

Lane Five is a small browser scorecard for one bowling game shared by five players. Its purpose is to demonstrate how a project config repository can supply profiles, skills, hooks, and specifications to a separate code repository.

## 2. Constraints

- The frontend is a static HTML/CSS/JavaScript application with no server-side component.
- The UI submits the number of fallen pins for each roll; the game model owns turn progression and scoring.
- Playwright lives in the separate `playwright/` project path.
- OpenSpec is the source of truth for feature behavior; ADRs record material technical choices.

## 3. Context and scope

Players enter rolls in order. The scorecard shows five rows, ten frames, cumulative scores, and the active player. AgentEnv configuration is kept in `dummy-project-config`; reusable profiles, a demo skill, and hook plugin are kept in `dummy-marketplace`.

## 4. Solution strategy

Use a pure scoring module (`frontend/game.js`) and a small DOM renderer (`frontend/app.js`). Keep browser acceptance cases in `playwright/tests/`. The initial behavior covers gutter games, one pin per roll, and spare games using five pins per roll. Strike bonuses are an active OpenSpec change.

## 5. Building block view

- `frontend/index.html`: semantic application shell and controls.
- `frontend/styles.css`: responsive visual presentation.
- `frontend/game.js`: player model, turn progression helpers, and score calculation.
- `frontend/app.js`: browser event wiring and scorecard rendering.
- `playwright/`: browser acceptance tests.

## 6. Runtime view

The browser loads `/frontend/`. A roll is validated against the remaining pins, recorded for the active player, and used to decide whether that player's frame has ended. The scorecard is redrawn from the recorded rolls.

## 7. Deployment view

Serve the repository as static files. Playwright starts Python's standard HTTP server for its local browser tests.

## 8. Cross-cutting concepts

The application has no account, persistence, or network API. Test state starts from a fresh page load. Globally selected AgentEnv hooks report lifecycle events and the active `BOWLING_PROFILE` during setup and use.

## 9. Architecture decisions

See [ADRs](../adrs/README.md).

## 10. Quality requirements

The first acceptance set covers five-player progression and three representative games. Controls need accessible labels and must remain usable on narrow screens.

## 11. Risks and technical debt

Strike bonus scoring and related bonus rolls are not in the initial acceptance set; their proposal is in `openspec/changes/strike-and-bonus-scoring/`.

## 12. Glossary

- **Frame**: one turn of up to two rolls, with extra tenth-frame rolls for a spare or strike.
- **Spare**: all ten pins fall in two rolls.
- **Strike**: all ten pins fall in one roll.
