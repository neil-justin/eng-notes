# Testing

## Choose and write tests

- Test observable behavior, not internals; refactoring private code should not require rewriting tests.
```text
test public behavior:
  call public entry point; assert observable result
  refactor private code without editing tests
```
- Pick the lowest test level that catches the bug: unit for pure rules (milliseconds), integration for real dependencies (seconds), and end-to-end for a critical full journey (minutes). Keep mostly fast unit tests, some integration tests, and few end-to-end tests.
```text
pure rule → unit test
real dependency, schema, or query → integration test
critical full HTTP journey → end-to-end test
test mix: mostly unit, some integration, few e2e
```
- Mock only boundaries you do not own, such as clock, network, or payment; never mock your own types.
```text
mock: clock, network, payment provider
never mock: own types and modules
```
- For schema, constraint, or query bugs, use the real database in a container with the same image locally and in CI.
```text
on schema, constraint, or query test:
  start database container from same image as CI
  run test against real database
```
- Add an integration test when a database-backed rule exists; add an end-to-end test when an HTTP journey must never break.
```text
database-backed rule → add integration test
critical HTTP journey → add end-to-end test
```
- For a bug fix, first add a test that fails on the current code, then make it pass.
```text
on bug fix:
  write test reproducing bug; assert it fails on current code
  change code until test passes
```
