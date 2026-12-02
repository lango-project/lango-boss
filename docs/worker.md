# Worker execution

`Worker` consumes registered job queues and invokes their handlers through Lango Server's HTTP-free Executor. It uses the same application directory, `deploy.xml`, `routes.xml`, and application name as the producer. It never starts an HTTP listener.

Worker configuration readers do not resolve HTTP JWT secrets or signing-key files. A worker can therefore use the application's deployment file without receiving the HTTP signing credentials.

## Embedded consumer

```lango
import js "@lango-project/lango-boss" as boss

createWorker(directory)
    return new boss/Worker(directory, {
        identity: {
            module: "@app/identity"
            handler: "resolveExecutionIdentity"
        }
        workers: 2
        pollingIntervalSeconds: 2
        startupTimeoutMs: 30000
        shutdownTimeoutMs: 30000
    })
```

Call `start()` and retain the instance for `close()`; both return Promises. A second start is rejected and close is idempotent. The identity provider is mandatory and uses the [Server execution identity contract](https://github.com/lango-project/lango-server/blob/master/docs/jobs.md). It must resolve live application authorization on every attempt, including current bans, revoked grants, policies, and real authentication freshness. A missing provider export fails startup before any work is claimed.

Return `authenticatedAt`, when present, as a safe integer millisecond number. Convert the database representation deliberately; do not replace the actual authentication time with the current time.

| Setting | Default | Meaning |
| --- | --- | --- |
| `identity` | Required | Application module and exported identity resolver. |
| `workers` | 2 | Executor threads, from 1 to 128; also polling concurrency per queue. |
| `pollingIntervalSeconds` | 2 | Poll interval; from 0.5 to 3600 seconds. |
| `heartbeatRefreshSeconds` | Automatic | Normally half the claimed job's heartbeat interval. An explicit value must be shorter than every consumed job's heartbeat; supported range is 0.5–29 seconds. |
| `cronMonitorIntervalSeconds` | 30 | Shared cron scan/lease interval, from 1 to 45 seconds. Second-precision schedules use pg-boss's second tick under that lease. |
| `cleanupIntervalSeconds` | 60 | Delay after a retention pass before starting another; from 1 to 86400 seconds. |
| `cleanupBatchSize` | 1000 | Maximum terminal records deleted per pass, from 1 to 10000. |
| `startupTimeoutMs` | 30000 | Executor startup deadline. Database operations also use configured database timeouts. |
| `shutdownTimeoutMs` | 30000 | Local execution shutdown grace period and subsequent pg-boss settlement drain bound. |

There is one dispatcher registration per queue, shared by all of that queue's paths. A polling registration can have several local lanes. The shared Executor limits simultaneous application execution to `workers`; the local waiting capacity is derived from the number of queues and lanes. A job's lease includes time spent waiting locally, so avoid registering very large numbers of busy queues on a small executor.

The worker's control-plane pool has four connections, separate from application SQL connections. The producer keeps its two-connection pool and never starts consumers implicitly. Startup uses a temporary producer driver to prepare queues and reconcile configuration. A retention pass protects Boss records from native terminal expiry before the consumer driver activates supervision and instance registration. When `jobs.xml` is present, cron also activates after system identity checks and reconciliation. See [scheduling](scheduling.md) and [retention cleanup](retention.md). Reconciliation and each cleanup pass use a temporary application SQL scope, closed when that operation finishes; no permanent extra cleanup pool is kept.

## Standalone process

```sh
lango-boss worker /path/to/application \
  --identity-module @app/identity \
  --identity-handler resolveExecutionIdentity \
  --workers 2
```

Use `--verbose` for the standard verbose logging mode. The identity module resolves from the application directory. Invalid options and startup failures exit with status 1. SIGINT/SIGTERM stop fetching, close execution, drain settlement, and release database resources. Failed shutdown sets a nonzero exit status. Only the CLI's own signal listeners are removed.

The CLI uses the same Worker implementation as embedded consumption. `lango-boss check <directory>` remains a configuration-only check and does not start a worker or verify live user permissions.

## Dispatch and authorization

A claimed record must carry a version-1 envelope for this application, a path registered on the physical queue that supplied it, a JSON-map input, and structurally valid source references. Unknown envelope fields, foreign application names, missing paths, or mixed user/system sources fail permanently before application code is invoked. Module and handler names always come from current route configuration.

The executor receives the actual job ID and `retryCount + 1` as the attempt number. It resolves live identity before calling the handler. No browser JWT is reconstructed or extended, and input fields cannot grant permissions or select a system profile. Multiple worker processes use the same database claims; there is no process-local authority cache.

Job timeout comes from the claimed pg-boss expiration metadata. The Executor receives the native AbortSignal combined with a local claim watcher's signal. The watcher checks the fetched attempt with pg-boss's fenced `touch()` about once per second, including jobs without a native heartbeat interval. Detected cancellation or claim loss aborts waiting/running execution and terminates blocking local code. New submissions also carry a 30-second native heartbeat. A failed database check is logged and does not imply loss of authority; expiration remains independently bounded. See [active cancellation](management.md#active-cancellation) for timing and side-effect limits.

## Outcomes

Workers use pg-boss per-job dispositions, with the fetched attempt retained for fenced settlement:

- Successful output completes the claimed attempt.
- Ordinary handler/provider failures, worker crashes, or interrupted execution enter the job's configured bounded retry policy.
- `job.reject(code)`, identity rejection, identity mismatch, missing permission, stale authentication, and invalid envelopes fail terminally without consuming the remaining automatic retries.

Terminal disposition uses pg-boss's `deadletter` result internally. With the standard queues created here and no dead-letter destination configured, the original job simply ends in `failed`; no separate dead-letter application queue is required.

Success is stored as an internal `{ version: 1, value: output }` envelope, preserving null, false, scalars, arrays, and maps without confusing them with missing output. Controlled failure output contains `{ version: 1, error: { code, permanent } }`; application input, tokens, and stack traces are not copied into that failure record. Native infrastructure failures can still be recorded by pg-boss itself. Public [status/result reads](reads.md) expose recognized results and controlled error codes without exposing native messages or stacks.

Per-job completion and failure carry the claimed retry count. If an earlier handler returns after its job was reclaimed, its disposition cannot complete or fail the newer active attempt. The Executor additionally responds to claim-loss cancellation to stop further local work where possible. This does not reverse side effects already committed.

## Transactions and shutdown

Application SQL commits and pg-boss completion are separate transactions in this implementation. An unclosed handler transaction is rolled back and rejected. An explicit application commit is durable even if the process dies before completion is recorded. Such a job can execute again: use the job ID or an application operation key to make effects idempotent. There is no exactly-once guarantee.

Shutdown first stops new queue fetches. Accepted local executions get the configured grace period; a deadline terminates the remaining worker threads and reports failure. The control-plane connection stays open while handlers' outcomes settle, and closes afterward. Interrupted execution is never completed as a success. A hard process or machine failure is recovered through pg-boss expiration/heartbeat supervision while another supervisor is available.

## Current limits

Management operations are available through the package's authorized [management API](management.md). Retention cleanup works independently of schedule configuration and stops with the Worker. Full process/node loss and network-partition fault injection, workload/index measurements, and release packaging remain separate validation work.

For the underlying settlement and heartbeat contracts, see the [pg-boss worker API](https://pgboss.io/api/workers).
