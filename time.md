# Time and calendars

## Calendar-day queries

- Treat a date filter as the service's local calendar day, not a UTC day or the caller's day.
- Map local midnight and the next local midnight to a half-open UTC range with the service's IANA zone: DST days can be 23 or 25 hours.
```sql
SELECT id FROM events
WHERE starts_at_utc >= (TIMESTAMP '2027-03-14 00:00:00' AT TIME ZONE 'America/New_York')
  AND starts_at_utc <  (TIMESTAMP '2027-03-15 00:00:00' AT TIME ZONE 'America/New_York');
```
- Start a day whose local midnight is skipped at the first valid local time.
- For a repeated midnight, choose the earlier UTC instant.
- Test calendar mapping across zones with fixed offsets, 23- and 25-hour DST days, half-hour DST shifts, skipped midnight, and repeated midnight.
- Assert consecutive local days meet exactly.
- Assert every UTC instant belongs to one local day.
- Keep the time zone ID in cache keys and invalidation for date-based responses: the same `date` string means a different UTC range in another zone.
- Inject the clock into handlers, jobs, and cutoff checks.
- Freeze the injected clock in tests instead of sleeping or relying on wall time.
```ts
vi.useFakeTimers();
vi.setSystemTime(new Date("2027-03-14T06:30:00Z"));
```
- Validate configured time zone names at startup: an unknown zone must fail fast, not fall back to the host's zone.
```ts
const zone = Intl.supportedValuesOf("timeZone").includes(timeZone) ? timeZone : null;
if (!zone) throw new Error(`Unknown time zone: ${timeZone}`);
```
