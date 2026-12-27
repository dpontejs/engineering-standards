# Engineering standards

The stack, quality bar and UI practices shared by my personal projects. One place says what the
standard is; CI and editor hooks check what can be checked by a machine.

**Principles**

1. **Few choices, made on purpose.** Two profiles cover every project. Leaving the profile takes an ADR in that project.
2. **A rule names who enforces it.** If a tool can check it, a tool does. The rest is a review question.
3. **Existing apps converge, they are not rewritten.** Old code gets better when it is touched; new code starts at the bar.
4. **Shared behavior, separate identities.** Apps have the same quality, not the same look.

## Contents

| Page | What it answers |
|---|---|
| [Profiles](docs/profiles.md) | Which stack does this project use, and why? |
| [Quality](docs/quality.md) | What must be true before code reaches `main`? |
| [UI and UX](docs/ui.md) | How should a screen behave, and what is the evidence? |
| [Shared CI](docs/ci.md) | How do the apps get checked, published and deployed? |

## Where each project stands

Measured on 2026-12-26. "Type errors" is `mypy --strict` over `src/`; "SQL in handlers" counts route
handlers that run SQL in their own body.

| Project | Profile | Front end | Type errors | SQL in handlers | Main gap |
|---|---|---|---|---|---|
| [Mandacaru](https://github.com/dpontejs/mandacaru) | App | React + TS | 44 | 12 of 17 | Types, queries inside handlers |
| [Today](https://github.com/dpontejs/today) | App | Server-rendered, moving to React + TS | 192 | 0 of 51 | No Makefile, front end |
| [Hachibu](https://github.com/dpontejs/hachibu) | App | React + TS | 498 | 23 of 76 | Types |
| [Geral](https://github.com/dpontejs/geral) | App | Hybrid | 869 | 0 of 155 | Most routes in one 3,000-line module, untyped JS |
| [lending-platform](https://github.com/dpontejs/lending-platform) | Platform | Minimal | – | – | Not started |

None of the four apps runs a type checker on Python in CI yet, and none has a protected `main`. Closing that is the next step.

## License

MIT
