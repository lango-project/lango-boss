# Scheduling

`Worker.start()` reconciles `jobs.xml` against the application's PostgreSQL schema before activating pg-boss cron. A producer does not activate schedules. The standalone worker command and embedded `Worker` use the same implementation.

```xml
<jobs identity="job_user" revision="1" timeZone="UTC">
    <defaults retryLimit="3" retryDelay="10" retryBackoff="true"
              retryDelayMax="300" expireInSeconds="900"
              failedRetentionSeconds="604800"/>
    <job name="daily-report" path="/reports/create" cron="0 3 * * *"
         timeZone="Europe/Istanbul" missed="once">
        <data>{"reportType":"daily"}</data>
    </job>
</jobs>
```

The exact job path must be registered in `routes.xml`. Its module, handler, queue, policy, and authentication freshness come from that route. Schedule data is a JSON map and cannot override execution identity or choose a module. `<data>` accepts XML-escaped text or CDATA.

## Definition fields

| Field | Default | Meaning |
| --- | --- | --- |
| Root `revision` | Required | Positive integer, at most 2147483647. Increase for each change to effective definitions. |
| Root `identity` | Required | Application-defined system profile shared by the file's jobs. |
| Root `timeZone` | `UTC` | Default IANA time zone. |
| Job `name` | Required | Unique stable schedule name within this application. |
| Job `path` | Required | Registered exact internal job path. |
| Job `cron` | Required | Valid cron expression. |
| Job `timeZone` | Root time zone | Per-job override. |
| Job `missed` | `skip` | `skip` or `once`; see downtime behavior below. |
| Job `precision` | `minute` | `minute` or `second`. Use `second` for schedules requiring every-second evaluation. |
| Job `enabled` | `true` | Disabled jobs remain defined but have no active native schedule. |

Retry/expiration/failed-retention fields may appear in `<defaults>` or on a job. Per-job values override defaults regardless of XML ordering. `retryLimit` may be zero; delay values and expiration must be positive integers, and `retryDelay` cannot exceed `retryDelayMax`. Expiration is at most 1209600 seconds. Worker [retention cleanup](retention.md) enforces each job's `failedRetentionSeconds` from its final failure timestamp.

## Revision and deployment rules

Reconciliation acquires an application-specific PostgreSQL transaction advisory lock. Revision checks, native schedule changes, and the ownership registry commit together. A failure rolls the entire reconciliation back.

- A higher revision installs the new definitions.
- The same revision with the same effective definitions is accepted. Object-key and job declaration ordering do not change the fingerprint. Restarting preserves pg-boss's occurrence cursor for unchanged cron, time zone, and precision.
- The same revision with different effective definitions fails startup.
- A lower revision fails startup and cannot restore older definitions.

The fingerprint includes normalized defaults, input data, system identity, enabled state, retry settings, and resolved queue assignments. Changing a route's queue therefore requires a schedule revision increase even if the text of `jobs.xml` stays the same. Handler code and permission changes are not schedule fingerprints; the live authorization rules still apply at execution.

An application with no `jobs.xml` initially uses revision zero and starts without cron. After any positive revision has been deployed, removing the file fails startup rather than silently removing schedules. To remove all schedules, deploy a higher revision with no jobs:

```xml
<jobs identity="job_user" revision="2"/>
```

For a rollback, publish the older desired definitions under a **new higher revision**. Do not decrement the revision. Keep the application's package name stable: it defines its database namespace.

Multiple replicas share database claims and occurrence cursors. A replica already running continues to read the current native schedule table; it does not periodically rewrite its startup XML. A newly starting replica carrying an older revision fails. During rolling deployment, keep old and new worker routes/handlers compatible until the old workers are drained: revision fencing protects schedule configuration, not the application code executing an already queued job.

## Ownership and pause state

Application and schedule names map to stable hashed pg-boss keys, so scoped npm names and human-readable schedule names work without adopting native key character restrictions. The registry keeps the original name and owning queue/key. Removing or moving a definition only removes its previously owned native schedule. It never deletes already queued jobs or unrelated native schedules. A new definition colliding with an unowned native key is rejected atomically.

The registry retains removed definitions as tombstones and preserves its operational `paused` flag across reconciliation, restarts, and removal/reintroduction. A paused job or `enabled="false"` has no native schedule. Enabling XML does not override an operational pause. Use the authorized [pauseSchedule/resumeSchedule management functions](management.md#schedule-pause-and-resume); direct edits to internal tables are not a supported application API.

## Authorization and downtime

Before cron is activated, Worker calls `Executor.authorize()` for each distinct system identity/target pair, including disabled definitions. This resolves the profile and checks its current policy/freshness without calling the job handler. Unknown or unauthorized profiles fail startup. The identity provider receives a preflight job context with `checking? == true`; it should not treat preflight as an executed job or grant different permissions. Every actual attempt resolves live authority again.

pg-boss owns cron leases, occurrence cursors, and concurrent schedule emission. `missed="skip"` does not replay occurrences missed during an uncovered gap. `missed="once"` emits at most one catch-up job for the latest applicable missed occurrence, rather than replaying every occurrence. Catch-up data is the configured map, not a generated history of occurrence timestamps. Normal due-window evaluation is still performed by pg-boss.

Schedules are not hard real-time timers. Minute schedules use the shared scan interval; second schedules use pg-boss's second tick within the scan lease. Native caches and in-flight scans mean a change or removal can overlap a previously read definition until that lease expires. Reconciliation does not cancel such emissions or already queued/running work. Handler effects still need idempotency, and successful application commits remain separate from queue completion.

See the [worker guide](worker.md) for `cronMonitorIntervalSeconds`, shutdown, and execution limits, and the [pg-boss scheduling API](https://pgboss.io/api/scheduling) for the underlying scheduling behavior.

## Verification

```sh
LANGO_TEST_POSTGRES='postgresql://user@127.0.0.1/test_database' npm run test:schedules
```

The real PostgreSQL suite checks mapping, stable cursors, revision fencing, atomic rollback, ownership, empty-file removal rules, persistent pause state, concurrent reconciliation, system-profile preflight, actual scheduled execution, and controlled-clock downtime behavior. `test:postgres` also includes the producer and consumer suites. Use an isolated test database.
