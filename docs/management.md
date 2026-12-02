# Job, queue, and schedule management

Management functions use the current queue/database/token scope, just like [job reads](reads.md). They are package functions, not methods on the producer lifecycle object. Configure the provider with `Boss.configure(builder)` or `Boss.executor(settings)` first.

```lango
import js "@lango-project/lango-boss" as boss

retryReport(input)
    return boss/retry(input.jobId)

cancelReport(input)
    return boss/cancel(input.jobId)

pauseReports(input)
    return boss/pauseQueue("reports")

resumeDailyReport(input)
    return boss/resumeSchedule("daily-report")
```

Every function requires the current token's explicit `boss.manage` policy, including queue/schedule inventory. No browser identity, system profile, SQL connection owner, or producer object becomes an administrator implicitly. HTTP applications must perform their normal live guard checks; the library does not know the application's principal tables or invoke HTTP Validate itself. No HTTP endpoints or management UI are installed automatically.

## Jobs

`retry(id)` and `cancel(id)` address a version-1 Boss record in this application's schema. Missing, invalid, foreign, and ambiguous IDs return null. Authorization is checked before lookup.

| Operation | Current state | Behavior |
| --- | --- | --- |
| `retry(id)` | `failed` | Grant one additional native attempt and move to `retry`. |
| `retry(id)` | Any other state | Return unchanged state. |
| `cancel(id)` | `created` or `retry` | Move to `cancelled`; it cannot subsequently be fetched under that queued state. |
| `cancel(id)` | `active` | Move to `cancelled` and request interruption of the active execution. |
| `cancel(id)` | `completed`, `failed`, or `cancelled` | Return unchanged state. |

The result contains `id`, `queue`, `previousState`, `state`, `changed`, `cancellationRequested`, and `reason`. `cancellationRequested` is true only when an active job was changed to cancelled. Other successful changes are not claims that an executing thread has stopped.

Retry requires the stored path and physical queue to remain registered in the caller's running configuration. Otherwise it returns unchanged state with `reason: "TargetUnavailable"`. If the native retry limit cannot be incremented safely, the reason is `RetryLimitExceeded`. Ordinary applied/no-op transitions have a null reason.

Retry preserves the job ID, input, and original user/system source. It does not run under the operator's identity, reset the retry counter, or create a new login time. The additional attempt resolves the original principal's live authority again; a ban, revoked grant, missing policy, or stale authentication can still fail it permanently. An operator's permission to request retry is not permission for the original job to execute. Native behavior is described in the [pg-boss job API](https://pgboss.io/api/jobs).

Row locks serialize simultaneous job changes with workers, cleanup, and other operators. Two retry requests that encounter the same failed state grant one extra attempt; the second sees the already retried state. Completion can win a race with cancel, in which case cancel returns unchanged completed state. No failed/cancelled job is implicitly restored to success.

## Active cancellation

Each claimed job has a local claim watcher while it waits/runs in the Executor. Approximately once per second it calls pg-boss's attempt-fenced `touch()` through the existing control driver. This also works for older jobs without a native heartbeat interval. Native heartbeat signals continue to be honored.

When the database confirms that the fetched attempt no longer owns an active claim, the watcher aborts that attempt's Executor signal. Queued local execution is prevented; running local code is terminated with its worker thread. Open application SQL transactions are rolled back when the thread's connection closes. The watcher stops and drains its in-flight check when dispatch settles; it creates no permanent extra pool or process-local authority registry.

`cancel()` returns after the database change, not after receiving a remote worker's stop acknowledgement. The worker learns about committed cancellation through its next successful claim check or native heartbeat. If cancellation is in an outer application transaction, it is invisible to other workers until commit. During a database outage a failed check is logged and does not prove claim loss; later checks or the normal deadline must resolve it.

Already committed SQL and external side effects cannot be undone. Remote side effects can still finish after local cancellation. Attempt fencing prevents the old disposition from completing or failing a newer attempt. Cancellation is not an exactly-once or instantaneous distributed-stop guarantee.

The watcher adds roughly one control query per second per dispatched job, including jobs waiting in the local Executor queue. It refreshes the heartbeat timestamp without extending native expiration. Large deployments should measure that workload; network-partition/process-loss testing remains separate work.

## Queue pause and resume

`pauseQueue(name)` and `resumeQueue(name)` return `{ name, paused, changed }`, or null for a queue not owned by this application's registry.

Preparing a configured job target registers its physical queue in the application registry. That ownership is retained when routes are later removed, so old backlog can still be managed. Unrelated native/internal queues are not adopted merely because they share the schema.

Pause is a persistent native database setting. It prevents subsequent queue fetches on all replicas, survives process restart, and does not prevent submission. Jobs already fetched, waiting locally, or running continue; use job cancellation when interruption is required. Preparing a producer or worker does not clear the pause. Repeating pause/resume is safe and reports `changed: false` when the requested state already holds. See the [pg-boss queue API](https://pgboss.io/api/queues).

## Schedule pause and resume

`pauseSchedule(name)` and `resumeSchedule(name)` operate on the currently deployed registry definition, under the same application advisory transaction lock used by XML reconciliation. They do not rewrite `jobs.xml` or increment its revision.

The result contains `name`, `paused`, `enabled`, `effectiveEnabled`, and `changed`, or is null when there is no currently present managed definition. `enabled` is the XML setting; `effectiveEnabled` requires XML enabled and management not paused.

Pause removes the owned native schedule and stores a persistent operational pause flag. Resume reinstalls the latest deployed definition only if its XML enabled flag is true. It cannot override `enabled="false"`. Repeated calls report unchanged state without clearing or duplicating definitions. Removed definitions retain their tombstone pause state for later reintroduction, but are absent from normal inventory and cannot be resumed while removed.

The advisory lock serializes reconciliation and management, so an old replica's management request uses the stored current definition. XML changes preserve operational pause. The native scan/cache lease can still emit work from an already read schedule; pause does not cancel such emissions or previously queued work. See [scheduling](scheduling.md) for revision and deployment rules.

## Inventory

`queues(options)` and `schedules(options)` return `{ items, nextCursor }`. Both accept only optional `limit` (default 50, range 1–200) and `cursor` (the previous page's returned name). Ordering is ascending by name; null next cursor ends traversal. No offset or total-count contract is provided. Cursor names are navigation positions, not access credentials; every call checks authorization and stays in the current application schema.

Queue items contain `name`, `paused`, `queued` (created/retry), `active`, and `failed` counts. Counts include only matching Boss application/version records, not unrelated native payloads. Schedule items contain `name`, `queue`, `path`, `cron`, `timeZone`, `enabled`, `paused`, and `effectiveEnabled`; they omit input data and removed definitions. Inventory is a current view, not a cross-page transaction snapshot. Limits bound returned items, not the cost of aggregate queries.

## Transactions and audit

Mutations join the current usable application SQL transaction. When no transaction is open, they create and commit a short one of their own. A rollback also rolls back job state, pause settings/native schedule changes, and their durable audit rows. Callers must roll back their transaction after a failed management operation. Queue notifications follow commit; no speculative local abort is issued from an uncommitted request.

Each valid mutation attempt, including an unchanged or missing target, inserts into the application's `lango_management_audit` table. It stores application, action, target, actor identity references, outcome metadata, and a timestamp. It does not copy input/result payloads, JWTs, cookies, client proofs, policies, or passwords. The actor records the manager; it never replaces the source attached to the job. Audit-write failure fails and rolls back an owned operation instead of silently applying an unaudited change.

Permission denial is logged as a warning without looking up a target. Management failures are logged at error level; verbose logs identify staged mutations. A staged log is not a commit receipt when an outer transaction remains open. Invalid arguments do not create durable mutation rows. Read/inventory access auditing and an audit retention/export policy are not automatic; applications/operators should manage those separately. The table is transactional application storage, not a tamper-proof external audit service.

## Verification

```sh
LANGO_TEST_POSTGRES='postgresql://user@127.0.0.1/test_database' npm run test:management
```

The real PostgreSQL tests cover original-identity retry and later permission loss, state/no-op transitions, transaction/audit rollback, concurrent retry, native queue pause across startup, schedule/XML interleaving and disabled definitions, application/registry scope, bounded inventory, blocking legacy-job cancellation, and audit-storage failure. They are also part of `test:postgres`.
