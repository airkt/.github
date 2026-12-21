# Contributing to Airkt

Airkt is built by a small team. These rules apply to every repository in the airkt organization unless its own CONTRIBUTING.md says otherwise.

## Where work is tracked

Every piece of work is an issue in [airkt-planning](https://github.com/airkt/airkt-planning), including bugs in a code repository, and a card on the organization's GitHub Project, which is the main tracker. Refer to work by its issue number, such as `airkt/airkt-planning#42`, in branches, pull requests and discussions.

## Types and scopes

Branches, commits and pull request titles share one set of types:

| Type | For |
| --- | --- |
| `feat` | New behaviour for users of the code |
| `fix` | A bug fix |
| `perf` | A speed, memory or size improvement |
| `refactor` | A code change that keeps behaviour the same |
| `test` | Tests only |
| `docs` | Documentation only |
| `build` | Gradle, dependencies, packaging |
| `ci` | CI workflows |
| `chore` | Anything else that ships no behaviour |
| `spike` | Throwaway exploration (branches only; spikes don't merge code) |

The scope names the part of the code the change touches, in lowercase: a module or area such as `runtime`, `engine`, `guest`, `plugin`, `cli`, `server`, `dashboard`, `bot` or `ci`. Leave it out when a change has no single scope.

## Branches

Trunk-based. Branch from `main` as `type/ID-short-name`, using the issue number from airkt-planning:

- `feat/42-manifest-signing`
- `fix/23-state-feed`
- `docs/34-integration-guide`
- `chore/15-ci`

## Commits

Every commit message starts with a title line in the form `type(scope): title`:

- `feat(runtime): verify the manifest signature before caching a bundle`
- `fix(engine): free the module when instantiation fails`
- `docs: add the integration guide`

The title is in the imperative, starts lowercase, has no full stop and stays under 72 characters. Say why in the body when the title doesn't. A breaking change adds `!` after the scope, as in `feat(runtime)!: drop protocol version 1`, and explains the break in the body.

## Pull requests

- Open the pull request early as a draft. The title follows the commit format, `type(scope): title`, because the squash merge turns it into the commit on `main`. Link the issue in the description.
- Fill in the template: before and after, how it was tested, and numbers if it touches speed.
- One approving review from someone other than the author. Reviewers answer within one working day.
- The author squash-merges once CI is green and the review is approved. The branch is deleted on merge.

## Definition of Done

- Merged to `main` through a reviewed pull request.
- CI is green: build, unit tests, lint, and the Wasm and JVM tests.
- New behaviour has tests at the right level.
- Docs touched by the change are updated.
- Performance work includes numbers from the reference phone.
- Spikes end with a written finding, not code in `main`.

## Security

Never report a vulnerability in an issue or a pull request. See [SECURITY.md](SECURITY.md).
