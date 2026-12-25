# Time and calendars

## Calendar-day queries

- Treat a date filter as the service's local calendar day in its IANA zone.
- Map local midnight to the next local midnight as a half-open UTC range; DST days can be 23 or 25 hours.
```sql
SELECT id FROM events
WHERE starts_at_utc >= (TIMESTAMP '2027-03-14 00:00:00' AT TIME ZONE 'America/New_York')
  AND starts_at_utc <  (TIMESTAMP '2027-03-15 00:00:00' AT TIME ZONE 'America/New_York');
```
- Start a day whose local midnight is skipped at the first valid local time.
- For a repeated midnight, choose the earlier UTC instant.
- Test calendar mapping across fixed offsets, 23- and 25-hour DST days, half-hour shifts, skipped midnight, and repeated midnight.
- Assert consecutive local days meet exactly and every UTC instant belongs to one local day.
- Keep the time zone ID in cache keys and invalidation for date-based responses.
- Inject the clock into handlers, jobs, and cutoff checks; freeze it in tests.
```ts
vi.useFakeTimers();
vi.setSystemTime(new Date("2027-03-14T06:30:00Z"));
```
- Validate configured zone names at startup; an unknown zone must fail fast, not fall back to the host zone.
```ts
const zone = Intl.supportedValuesOf("timeZone").includes(timeZone) ? timeZone : null;
if (!zone) throw new Error(`Unknown time zone: ${timeZone}`);
```
