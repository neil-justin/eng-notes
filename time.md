# Time and calendars

## Calendar-day queries

- Treat a date filter as the clinic's local calendar day, not a UTC day or the caller's day; map local midnight and the next local midnight to a half-open UTC range with the clinic's IANA zone, since DST days can be 23 or 25 hours.
```sql
SELECT id FROM slots
WHERE starts_at_utc >= (TIMESTAMP '2027-03-14 00:00:00' AT TIME ZONE 'Asia/Manila')
  AND starts_at_utc <  (TIMESTAMP '2027-03-15 00:00:00' AT TIME ZONE 'Asia/Manila');
```
- Keep the time zone ID in cache keys and invalidation for date-based responses; the same `date` string means a different UTC range in another zone.
- Inject the clock into handlers, jobs, and cutoff checks; freeze it in tests instead of sleeping or relying on wall time.
```ts
vi.useFakeTimers();
vi.setSystemTime(new Date("2027-03-14T06:30:00Z"));
```
- Validate configured time zone names at startup; an unknown zone must fail fast, not fall back to the host's zone.
```ts
const zone = Intl.supportedValuesOf("timeZone").includes(clinicZone) ? clinicZone : null;
if (!zone) throw new Error(`Unknown clinic time zone: ${clinicZone}`);
```
