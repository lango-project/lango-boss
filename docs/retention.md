# Retention cleanup

Worker enforces the version-1 envelope's `failedRetentionSeconds` for jobs in the terminal `failed` state. The default is seven days. Scheduled jobs may override it through `jobs.xml` defaults or individual job settings. The deadline starts at pg-boss's final `completed_on` failure timestamp, not submission time or the first failed attempt.

Created, retrying, and active jobs are never deleted by Boss retention cleanup. A manual retry that wins the row lock keeps the record; if cleanup has already deleted an expired record, a later retry cannot restore it. A later final failure starts a new retention period.

Completed and cancelled jobs retain the existing seven-day terminal storage policy, independent of `failedRetentionSeconds`. A terminal record with no completion timestamp is left intact. Missing, nonnumeric, fractional, zero, negative, or out-of-range failed-retention metadata uses the seven-day fallback so malformed records cannot break a sweep or request unlimited retention. Normal submissions validate metadata before execution.

## Ownership and native retention

Cleanup only visits records in this application's hashed schema whose version and application name identify a Boss envelope. It leaves other applications and unrelated native records alone. It does not depend on the current route list: removing a route or schedule does not prevent its old terminal jobs from eventually expiring.

Boss submissions and schedule emission set native `deleteAfterSeconds` to zero. The native terminal cleanup therefore cannot remove a job earlier than its configured failed-retention deadline. Each Boss cleanup pass also protects existing matching records with nonzero native deletion settings before deleting expired records. Worker performs its first pass before enabling its own pg-boss supervision. Other, older supervisors should be drained during an upgrade; a deletion that committed before protection cannot be reversed.

Native `retentionSeconds`, which limits storage of waiting/retrying jobs, is unchanged. It is a separate pg-boss policy and is not a failed-job retention setting. Heartbeat and expiration supervision also remain active. See the [pg-boss retention options](https://pgboss.io/api/jobs#sendname-data-options).

## Lifecycle and concurrency

A cleanup pass runs during Worker startup, then periodically while it is running. The standalone CLI uses the same Worker. No `jobs.xml` is required. A producer alone does not perform cleanup, so keep at least one Worker available for terminal records to expire.

```lango
createWorker(directory)
    return new boss/Worker(directory, {
        identity: {
            module: "@app/identity"
            handler: "resolveExecutionIdentity"
        }
        cleanupIntervalSeconds: 60
        cleanupBatchSize: 1000
    })
```

Each pass deletes at most `cleanupBatchSize` records, oldest completion first. One SQL statement selects and deletes candidates under row locks with `SKIP LOCKED`. Multiple replicas may sweep concurrently without deleting the same record twice or waiting on a row held by a concurrent retry. The schema adapter is tied to the pinned pg-boss version; its internal SQL is not an application API.

The batch bound limits deletions, not the number of rows examined or protected from native deletion. Large histories and long configured retention periods may require indexing or a dedicated retention worker in a later version. Native aggregate statistics can lag direct cleanup until their next refresh.

The next timer is armed after the previous pass finishes, so local passes never overlap. A full batch is followed by the normal delay, not an unbounded drain loop. Expiry is eventual: database downtime, all workers being stopped, locked rows, and large backlogs can postpone deletion. This is not an exact-time erasure guarantee.

Startup cleanup failure rejects Worker startup. Later failures are logged at error level and retried on the next periodic pass. Verbose mode reports how many terminal records were deleted without logging their payloads. Worker close cancels the timer and waits for an in-flight pass before releasing resources. Cleanup queries use the application's database timeout; this wait is separate from the handler shutdown grace period.

## Tests

```sh
LANGO_TEST_POSTGRES='postgresql://user@127.0.0.1/test_database' npm run test:retention
```

The real PostgreSQL tests cover custom short/long failed lifetimes, independent successful/cancelled retention, live-state exclusion, malformed metadata, ownership, bounded concurrent deletion, retry locking, startup protection, periodic execution, and shutdown. They are also included in `test:postgres`.
