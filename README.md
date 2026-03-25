# moon v2: `internal` task triggered by `moon ci`

Minimal reproduction showing that in moon v2, a task marked as `internal: true` can be kicked off directly when running `moon ci`.

## Setup

- **moon v2** installed via proto (see `.prototools`)
- A single project (`app/`) with two tasks:
  - `internal-task` — marked `internal: true`, should only run as a dependency of another task
  - `public-task` — a normal task that does **not** depend on `internal-task`

## Steps to reproduce

1. Push this repo to GitHub
2. Open a pull request (or push to `master`)
3. Observe the GitHub Actions run

## Expected behavior

`moon ci` should only run `public-task`. The `internal-task` should be skipped because it is marked as `internal: true` and no other task depends on it.

## Actual behavior

`moon ci` runs **both** `public-task` and `internal-task`, ignoring the `internal` flag.
