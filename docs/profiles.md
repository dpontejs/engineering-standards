# Profiles

A profile is a default stack for a kind of project (a *golden path*, or *paved road*). Pick by the
problem, not by what would be interesting to use.

| | App | Platform |
|---|---|---|
| **Use when** | One service, one team, modest traffic | Several services with separate data, money, events between them |
| **Back end** | Python 3.12, FastAPI, uv | Same |
| **Data** | SQLite in WAL mode, plain SQL migrations | Postgres, one logical database and one role per service |
| **Shape** | Modular monolith, scheduler in the same process, always one copy | Services drawn around bounded contexts, copies as needed |
| **Deploy** | Shared k3s cluster with GitOps | Same |
| **Projects** | Geral, Today, Hachibu, Mandacaru | lending-platform |

If you are unsure, it is an App.

## Why SQLite for apps

The database is a file next to the only process that uses it: no server to run, patch or pay for, and
tests use the real engine. The cost is one writer at a time and one machine.

**Move to Postgres when** a second process or machine needs to write, writes start waiting on each
other, or a feature needs something SQLite lacks. Until then it adds a server to operate and solves
nothing.

The app runs as a single copy on purpose: an update stops the old one before starting the new one, so two
processes never write to the same file or send the same reminder twice. The price is a few seconds of
downtime per deploy. The volume lives on one node with no replica, so **the backup is the only second
copy of the data**.

## Deploy

Both profiles run on the same cluster, and git is the only way in (*GitOps*):

1. CI builds the image for x86 and ARM, starts each one and checks that it answers.
2. On `main`, it publishes the image under the commit, `sha-<commit>`. That tag never moves.
3. CI writes the tag to the `cluster` branch of [infra](https://github.com/dpontejs/infra/tree/cluster), and
   [Flux](https://fluxcd.io/) applies it.

Rolling back is reverting that commit. Nobody needs cluster credentials to deploy, CI included. Secrets are
created in the cluster by hand and never committed.

## Front end

**React + TypeScript + Vite is the default.** Server-rendered HTML is for pages people mostly read, and
for e-mail.

| The screen is mostly | Use | Because |
|---|---|---|
| Interaction and state: boards, forms, games, anything that updates in place | React + TS | State and types pay for the build step |
| Reading: articles, tables, a landing page opened from a link | Server-rendered (Jinja) | Shows content without waiting for JavaScript |
| Both | Server-rendered page with React on the interactive parts (*islands architecture*) | Each part pays only for what it needs |

An existing server-rendered app moves one screen at a time (*strangler fig*), starting with the next
screen that is new or being redone. Never as one big rewrite.

- **Today** is an app people operate, so it moves to React screen by screen.
- **Geral** stays hybrid: pages reached from a newsletter link stay server-rendered; interactive parts
  move to React + TS. Its three.js scenes stay and gain types.

## Project layout (App)

```
src/<package>/
  app.py          application factory: settings, migrations, routers. No business rules
  config.py       settings from the environment; refuses to start if a required one is missing
  db.py           connection and migration runner
  migrations/     NNN_name.sql, never edited after release
  <domain>/       routes, rules and queries of one domain
web/              React + TS + Vite
tests/
docs/adr/         decisions that are expensive to reverse
docs/features/    one page per large feature
Makefile  Dockerfile  .env.example
compose.yml       running the image locally; production lives in the infra repo
```

A small domain can be a single module. Split it into `routes.py`, `rules.py` and `repo.py` when it stops being
easy to read in one go.
