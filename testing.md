# Testing

## Strategy

- Test behavior, not implementation.
- Testing trophy: mostly fast unit tests, some integration, few end-to-end.
- Pick the lowest level that catches the bug:
  - unit: pure rule, milliseconds
  - integration: real dependency, seconds
  - end-to-end: full journey, minutes
- Mock only boundaries you do not own: clock, network, payment. Never mock your own types.
- Real schema, constraint, and query bugs need the real database in a container (Testcontainers); same image locally and CI.
- Add integration tests when a DB-backed rule exists; add end-to-end tests when an HTTP journey must never break.
