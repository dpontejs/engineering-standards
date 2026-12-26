# Shared CI

One workflow, [`app.yml`](../.github/workflows/app.yml), used by every app. Fixing it here fixes it
everywhere, and each app decides when to take the new version.

```yaml
# .github/workflows/ci.yml in the app
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: write # tags and releases, on main only
  packages: write

jobs:
  ci:
    uses: dpontejs/engineering-standards/.github/workflows/app.yml@v1
    with:
      app: mandacaru
      node: true
    secrets:
      INFRA_DEPLOY_KEY: ${{ secrets.INFRA_DEPLOY_KEY }}
```

## What it does

| Job | When | What |
|---|---|---|
| `check` | Every pull request and `main` | `make install`, `make lint`, `make test` |
| `image` | Same, on x86 and ARM | Builds the image and runs `scripts/smoke.sh <image>` |
| `publish` | `main` only | Joins both architectures, creates the release, writes the version to the cluster branch |

## What the app provides

- `make install`, `make lint` and `make test`. Lint includes types.
- `scripts/smoke.sh <image>`: starts a container named `smoke`, checks what must work, and exits non-zero if
  anything fails. On failure CI prints the container's log.
- `.releaserc.json`, which turns commit types into versions.
- A folder `k8s/<app>/` in the `cluster` branch of [infra](https://github.com/dpontejs/infra/tree/cluster).

## Versions

Apps point to a tag (`@v1`), never to `main`. `v1` moves only for changes that no app has to react to; anything
else becomes `v2`, and each app moves on its own pull request. A change is tried first on one app,
pointing at the commit, before the tag moves.
