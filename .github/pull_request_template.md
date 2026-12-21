<!-- Title: type(scope): title, for example feat(runtime): verify the manifest signature. See CONTRIBUTING.md. -->

## What changes

Closes airkt/airkt-planning#

## Before and after

## How it was tested

## Numbers

Only when the change touches speed, memory or size: results from the ota CLI on the reference phone.

## Checklist

- [ ] CI is green: build, `./gradlew check` and lint
- [ ] New behaviour has tests at the right level
- [ ] Docs touched by the change are updated (README, design docs, or a decision record)
- [ ] Play policy: no code loaded outside the VM, no new generic access to Android APIs from host services
- [ ] Update path: signatures, hashes and HTTPS still checked; no secrets in code
