# API reference

All management functions use the current trusted queue/database/token scope. Their authorization is not provided by possession of a job ID. Unless described as asynchronous, these are synchronous Lango calls.

## Package exports

| Export | Contract |
| --- | --- |
| `loadConfiguration(directory)` | Read and validate package/deployment/job/schedule configuration without opening PostgreSQL or starting handlers. Returned database settings may contain credentials. |
| `Boss(directory)` | Producer lifecycle object. |
| `Worker(directory, settings)` | Consumer lifecycle object with mandatory live identity provider. |
| `jobs(options = null)` | `boss.manage` list returning `{ items, nextCursor }`; queue/path/state filters, limit 1–200 (default 50), opaque cursor. |
| `job(id)` | `boss.manage` detail/result including input and restricted identity references, or null. |
| `retry(id)` | `boss.manage` mutation; only failed jobs receive one extra native attempt. |
| `cancel(id)` | `boss.manage` mutation; created/retry/active become cancelled. Active cancellation is a request, not stop acknowledgement. |
| `queues(options = null)` | `boss.manage` inventory of owned queues, pause state, and queued/active/failed counts. |
| `schedules(options = null)` | `boss.manage` inventory of currently present definitions and effective enabled state. |
| `pauseQueue(name)` / `resumeQueue(name)` | Persistently control new fetches; submission and already fetched jobs continue. |
| `pauseSchedule(name)` / `resumeSchedule(name)` | Change the persistent operational pause flag under the reconciliation lock; resume cannot override XML disabled state. |

Queue/schedule inventories accept limit 1–200 (default 50) and a returned name cursor. Mutations join an existing usable transaction or use a short one of their own; audit rows commit/rollback with the state change. See [management return maps and transitions](management.md).

Subpath exports `./queue`, `./transaction`, `./schedule-transaction`, and `./management-transaction` are trusted framework integration hooks. They are not request-body plugin selectors or a substitute for public authorization checks.

## Boss instance

| Method | Result |
| --- | --- |
| `start()` | Promise; migrate/prepare storage and registered queues. One start per instance. |
| `configure(builder)` | Attach the queue provider to an existing Server builder; return builder. Requires started Boss. |
| `executor(settings)` | Create a Server Executor with the queue provider. Caller owns its start/close lifecycle. |
| `close()` | Promise; stop the producer driver. Repeated close is safe. |

`start()` does not consume jobs, activate schedules, or run cleanup. [Producer details](producer.md).

## Worker instance

`start()` and `close()` return Promises. Worker prepares queues, system-profile checks, revision reconciliation, startup retention, and then activates consumption/scheduling. Close stops fetches and drains execution/settlement. See [worker settings](worker.md#embedded-consumer) for bounds.

| Setting | Default |
| --- | --- |
| `identity: { module, handler }` | Required. |
| `workers` | 2. |
| `pollingIntervalSeconds` | 2. |
| `heartbeatRefreshSeconds` | Native automatic interval. |
| `cronMonitorIntervalSeconds` | 30. |
| `cleanupIntervalSeconds` | 60. |
| `cleanupBatchSize` | 1000. |
| `startupTimeoutMs` / `shutdownTimeoutMs` | 30000 each. |

Per-attempt expiration comes from trusted claimed-job metadata. Claim checks run about once per second per local dispatched job. A process shutdown deadline, application SQL timeout, native lease supervision, and the handler expiration are distinct bounds.

## Queue context

| Call | Contract |
| --- | --- |
| `queue.send(path, input)` | Validate exact registered target, JSON map input, current target policy/freshness; submit on current SQL connection and return job UUID. |
| `queue.get(id)` | Owner-scoped summary/result or null; match client/user/grant and current target authorization. |

The context is bound to its original SQL/token scope. Reuse after that scope closes throws. Callback inheritance does not prolong scope lifetime. Read failures are not converted to apparent missing records. See [read maps](reads.md#return-maps).

## Handler execution context

Job handlers receive input and can use SQL, log, a readonly execution token, job metadata, and the queue provider. There is no HTTP response or browser token-renewal lifecycle. `job` exposes `id?`, `path?`, `queue?`, `attempt?`, `source?`, `checking?`, and `reject(code)` through Server. The identity provider sees checking=true during startup preflight; actual attempts check authority again.

Successful null/false/scalar/array/map results are preserved. Controlled failures expose only code/permanent metadata. Automatic retries use the job's bounded retry settings; a permanent rejection skips them. [Execution contract](https://github.com/lango-project/lango-server/blob/master/docs/jobs.md).

## Configuration and CLI

`routes.xml` job definitions require exact path, module, exported handler, and physical queue. They support Server group/include policy inheritance and stay out of HTTP routing. `deploy.xml` must configure PostgreSQL. `jobs.xml` is optional until a positive revision is deployed; subsequently clear schedules with a higher empty revision rather than removing the file.

```sh
lango-boss check /path/to/app
lango-boss worker /path/to/app --identity-module @app/identity --identity-handler resolveExecutionIdentity --workers 2 --verbose
```

`check` performs structural configuration validation only; it does not verify live identities or connect to the database. Worker reports startup/shutdown failure with nonzero status. No management HTTP/CLI application is installed by the core package; the reports example supplies its own local operator tool.
