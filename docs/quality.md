# Quality

What must be true before code reaches `main`. Each rule says who enforces it: **CI**, a **hook** in the
editor or agent, **GitHub** settings, or a person in **review**.

| Topic | Rule | Enforced by |
|---|---|---|
| Commands | Every repo has `make install`, `test`, `lint`, `fmt` and `dev` | CI, hooks |
| Lint | ruff with `E F I UP B SIM`, and `ruff format` | CI, hook |
| Types | mypy strict and TypeScript strict | CI |
| API contract | Front-end types are generated from OpenAPI; CI fails when they are stale | CI |
| Tests | Business rules and authorization are tested | CI, review |
| Dependencies | Lockfile committed; Dependabot alerts and updates on | GitHub |
| Secrets | Only in the environment; secret scanning on | GitHub |
| Structure | Routes grouped by domain; no SQL in a route handler | Review |
| Operation | Health endpoint, useful logs, backup, uptime check | Checklist below |
| Merge | `main` is protected and needs a green CI | GitHub |

## Types

New modules are strict from the first commit. Existing modules enter a list of exceptions, and **the
list only shrinks**: when you change a module on it, consider taking it off.

```toml
[tool.mypy]
strict = true
files = ["src"]

# Not typed yet. This list only shrinks.
[[tool.mypy.overrides]]
module = ["app.legacy_module"]
ignore_errors = true
```

Why not fix everything at once: hundreds of edits with no change in behavior, reviewed by nobody.
Why not a looser setting for all: new code would inherit the old bar.

## Lint

```toml
[tool.ruff]
line-length = 110
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]
```

A repo that already uses another line length keeps it. Reformatting everything is noise in `git blame`.

## API contract

The back end is the source of truth. FastAPI publishes the schema, a generator writes the TypeScript
types, and CI regenerates them and fails if anything differs. Renaming a field then breaks the
build, not the screen.

## Tests

- Test the rule, not the framework: what is decided, who may do it, what happens on a repeated request.
- Every route that reads or writes a person's data has a test where **another person** tries it.
- A bug found by hand becomes a failing test before it is fixed.
- The database in tests is the real engine. Mock the network, not your own code.
- **There is no coverage target.** A fixed number rewards tests that run lines and assert nothing.
- Skipping or weakening a test to get a green build needs a written reason.

## Structure

- A handler reads the request, calls the domain and shapes the response. Queries and rules live in functions
  that can be tested without HTTP.
- `app.py` wires things together and holds no routes beyond the health check.
- A file past roughly 500 lines is a prompt to ask whether it has two jobs, not an automatic failure.
- Shared code between apps is copied until the third or fourth copy hurts. While it is a copy, **a
  security fix goes to every app that has it**.

## Decisions

An [ADR](https://adr.github.io/) is written only when a decision is expensive to reverse: database,
broker, authentication, model provider, service boundary. Half a page: context, options, choice, cost.
Everything else goes in the pull request description.

## New project checklist

- [ ] Profile chosen; leaving it has an ADR
- [ ] `make install && make lint && make test` works on a fresh clone
- [ ] `.env.example` lists every variable; the app refuses to start without the required ones
- [ ] CI runs lint, types and tests, then builds the image and starts it as a smoke test
- [ ] `main` protected; Dependabot and secret scanning on
- [ ] Image builds for x86 and ARM, runs as a non-root user with a read-only filesystem, and has a health check
- [ ] Logs say what failed and for which request, with no passwords, tokens or personal data
- [ ] Backup configured, **and restored once**
- [ ] Uptime check on the public address
- [ ] README says what it is, how to run it and what was decided
