# Queue producer integration

The producer uses the application's PostgreSQL configuration from `deploy.xml`, job targets from `routes.xml`, and stable `package.json` name. It does not require a second database URL. SQLite is not supported by Boss.

## Lifecycle

The public package exports `Boss` in addition to `loadConfiguration`.

| Method | Behavior |
| --- | --- |
| `new Boss(directory)` | Loads and validates application configuration without connecting. |
| `start()` | Opens the producer's control-plane pool, installs/migrates its pg-boss schema, and prepares registered queues. Returns a Promise. |
| `configure(builder)` | Registers the request-scoped queue factory on a Server Builder and returns that builder. Call after start resolves. |
| `executor(settings)` | Creates an HTTP-free Server Executor with the same queue integration. Settings must include its live identity provider. The caller starts/closes the executor. |
| `close()` | Closes the producer's control-plane pool. Returns a Promise; repeated close is safe. |

`start()` can only be called once. Producer startup does not consume jobs or activate schedules, supervision, or job handlers. The control-plane pool has two connections and uses Server's configured connection/query timeouts. Queue submission does not borrow one of these connections.

Each application uses a pg-boss schema derived from the SHA-256 hash of its package name (`lango_` followed by 32 hexadecimal characters). Applications sharing a database can use the same queue names without sharing job storage. Keep the application name stable across deployments. Initial schema setup requires the database role to be allowed to create the schema and its objects.

Close HTTP servers and executors before closing Boss. Those components own the active SQL scopes; closing the control-plane pool does not revoke already-created senders or undo committed jobs.

## Server Builder

```lango
import js "@lango-project/lango-boss" as boss
import js "@lango-project/lango-server" as server

createApplication(directory, settings)
    producer = new boss/Boss(directory)
    return chain producer.start()
      then(ignored)
        capture directory
        capture settings
        capture producer
        builder = new server/Builder(directory)
        builder.configure(settings)
        producer.configure(builder)
        builder.endpoint({
            path: "/reports/request"
            module: "@app/reports"
            handler: "requestReport"
            policy: "login"
        })
        return {
            server: builder.build()
            boss: producer
        }
      catch(error)
        capture producer
        return chain producer.close()
          then(ignored)
            capture error
            throw error
```

The caller starts the returned Server and closes both components during shutdown. Its Builder database settings must describe the same application database used by Boss. This initial integration takes job targets from the application's XML route configuration; adding HTTP endpoints to a Builder does not make them queue targets.

Server prepares `context queue` before Register, Validate, middleware, or the application handler runs. No Boss dependency is added to Server itself. The registered factory is loaded from the application's installed Boss package.

## Sending

```lango
requestReport(input)
    context queue
    id = queue.send("/reports/create", {
        reportType: input.reportType
    })
    return {
        jobId: id
    }
```

`send` is synchronous in application code and returns a job ID. It resolves an exact registered job path to its queue, checks the current token's policy and any password freshness requirement, and serializes the input as a JSON map. Unknown paths, invalid data, missing permission, stale authentication, closed SQL scopes, and database errors throw. The application controls the HTTP response; Boss does not require a special status or response envelope.

If a Lango transaction is active, the job insert uses that same PostgreSQL connection and transaction. It is invisible to other connections until commit, and a rollback removes it together with the application's writes. A nested rollback marks the transaction rollback-only as usual. A failed or rollback-only transaction cannot enqueue.

Without an active transaction, send opens and commits its own short transaction before returning. It does not wrap unrelated application writes in that transaction. Use an explicit Lango transaction to make those writes atomic with submission.

A job ID returned inside an active transaction is provisional until the caller commits. Returning from a handler with its transaction still open rolls back the job and fails the request. Retaining a sender after its request/job scope closes does not permit reuse.

If a commit loses its connection, propagate the failure and investigate the outcome; Boss does not automatically resend. The current implementation has no submission deduplication guarantee. Use application operation keys and idempotent handlers where retries or uncertain outcomes matter.

## Source identity and envelope

The producer derives trusted source references from the current execution token. HTTP/user jobs contain clientId and, when present, userId/grantId. System executions contain their explicit identity profile. Job input cannot select the trusted source, queue, module, or handler. Input may itself contain fields called `source` or `policy`; they remain ordinary application data.

The version-1 internal envelope contains application name, path, input, trusted source, and failed-retention metadata. The framework does not copy browser JWTs, cookies, client proofs, old policy claims, or authenticatedAt into that envelope. An eventual consumer must still resolve live identity and authorization on every attempt.

Submissions specify three retries, a 10-second initial backoff, a 300-second backoff cap, 900-second expiration, and a 30-second heartbeat. The seven-day failed-retention value is stored as metadata and enforced by [Worker cleanup](retention.md); it is not mapped to pg-boss `retentionSeconds`. Boss disables native terminal deletion on these records so a different native terminal deadline cannot delete them early. The producer alone does not run cleanup or settle retries.

## HTTP-free jobs

```lango
createReport(input)
    context queue
    start_trans()
    try
        update = SQL
            update reports set prepared = true where id = :id
        update.id = input.id
        update.execute()
        childId = queue.send("/reports/deliver", {
            reportId: input.id
        })
        commit_trans()
        return childId
    catch error
        rollback_trans()
        throw error
```

Create the executor through `producer.executor(settings)` to prepare the sender after the attempt's live identity has been resolved. Job handlers and nested Lango callbacks then use queue just like HTTP handlers. No browser context or HTTP response is synthesized.

The producer prepares storage and sends jobs. The same queue scope provides owner-scoped `queue.get(id)`; package management functions provide authorized listing and detail. See [status and results](reads.md). [Worker](worker.md) provides consumption, settlement, schedule reconciliation, and retention cleanup separately. Administrative retry/cancel and queue/schedule management remain implementation work.
