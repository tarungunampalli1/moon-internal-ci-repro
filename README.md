# moon v2: `internal` tasks triggered directly by `moon ci`

Minimal reproduction showing that in moon v2, `moon ci` ignores the `internal: true` flag and runs internal tasks directly.

## Setup

- **moon 2.1.1** installed via proto (see `.prototools`)
- Global inherited tasks in `.moon/tasks/node.yml`
- A single project (`app/`) with a source file (`src/index.ts`)

## Bug

`moon ci` runs tasks marked `internal: true` directly, rather than only allowing them to run as dependencies of other tasks.

### Case 1: Internal task with `inputs`

`_internal.eslint` is marked `internal: true` and has `inputs`. A public task `lint.eslint` extends it. When source files change, `moon ci` runs **both** `_internal.eslint` and `lint.eslint` directly, instead of only `lint.eslint`.

### Case 2: Internal task without `inputs`

`_internal.execute-deps` is marked `internal: true` with **no inputs**. It expects to be called with `args` from a parent task (`build.assets`). `moon ci` runs it directly anyway — without the required args — causing it to fail.

## Steps to reproduce

1. Push this repo to GitHub
2. Open a pull request that modifies `app/src/index.ts`
3. Observe the GitHub Actions `moon ci` run

## Expected behavior

`moon ci` should only directly run non-internal tasks: `lint.eslint`, `build.assets`, `public-task`. Internal tasks should only run when pulled in as dependencies.

## Actual behavior

`moon ci` also runs `_internal.eslint` and `_internal.execute-deps` directly, ignoring `internal: true`. The latter fails because it doesn't receive the `args` that would normally be passed from `build.assets`.
