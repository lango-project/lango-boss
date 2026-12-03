# Getting started

Lango Boss connects application SQL transactions to PostgreSQL-backed jobs. Start with the [reports application](../examples/reports/README.md), shipped as both Lango source and compiled `dist/` files. It demonstrates HTTP submission, live identity, a separate worker, scheduling, owner status reads, and a local management CLI.

## 1. Use the application's PostgreSQL settings

Keep a stable package name and one `deploy.xml` for Server and Boss:

```xml
<deploy>
    <database type="postgresql" connectionEnv="APP_DATABASE_URL"/>
</deploy>
```

Boss does not have its own connection URL setting. It requires PostgreSQL and Node.js 24+. Use Lango Server 0.2.4 or later; earlier published versions do not contain the required execution/database hooks.

## 2. Declare an internal target

```xml
<routes>
    <job path="/reports/create" module="@app/reports"
         handler="createReport" queue="reports" policy="reports"/>
</routes>
```

The path is exact and internal. It is not exposed over HTTP. Module and handler selectors come from configuration, not job input. See [internal configuration](https://github.com/lango-project/lango-server/blob/master/docs/jobs.md).

## 3. Attach the producer to Server

```lango
import js "@lango-project/lango-boss" as boss

attachQueue(directory, builder)
    producer = new boss/Boss(directory)
    return chain producer.start()
      then(ignored)
        capture producer
        capture builder
        producer.configure(builder)
        return producer
```

Configure the builder's normal HTTP routes/events separately. Retain the producer and close it after HTTP stops. Starting a producer prepares storage; it does not start consumers or cron. See [producer integration](producer.md).

## 4. Submit from a handler

```lango
submitReport(input)
    context queue
    start_trans()
    id = queue.send("/reports/create", {
        reportType: input.reportType
    })
    commit_trans()
    return {
        jobId: id
    }
```

Validate input and update application data inside the same transaction when those changes must commit with submission. Without an existing transaction, `send()` uses a short transaction of its own. It derives the original identity from the trusted token context and cannot accept a replacement source in input.

## 5. Resolve authority on each execution

Implement a shared application identity service and register its exported module/handler on the Worker. Read current user/client/grant state, bans, policies, and real authentication time. A null/false result rejects permanently; infrastructure exceptions remain retryable. System profiles must also be resolved explicitly. See the [Server identity contract](https://github.com/lango-project/lango-server/blob/master/docs/jobs.md#live-identity-provider).

Do not reconstruct a browser JWT or replace a stale authentication time with now. HTTP authorization and worker authorization may share application logic, but queue execution is independent of HTTP Validate throttling.

## 6. Run a worker

```sh
lango-boss worker /path/to/app --identity-module @app/identity --identity-handler resolveExecutionIdentity
```

An embedded `Worker(directory, settings)` uses the same core. SIGINT/SIGTERM stop admission and drain work within configured bounds. The worker can run without HTTP signing credentials. See [worker execution](worker.md).

Handlers use ordinary synchronous Lango SQL. They can read `context job`, the readonly token, log, and queue; nested callbacks inherit the same contexts. Use `job.reject(code)` for controlled permanent failure. Make effects idempotent by job ID or an application operation key: application commits and queue settlement are separate.

## 7. Add schedules and read outcomes

Put revision-controlled cron definitions in `jobs.xml`. Worker startup validates each system profile/target before activating cron. Use [scheduling](scheduling.md) for deployment and missed-occurrence rules.

Owners call `queue.get(id)`. Management functions require `boss.manage`; list pages are bounded and do not expose payloads. Use [status/results](reads.md) and [management](management.md). [Retention cleanup](retention.md) runs with Worker, not the producer alone.

## 8. Build before deployment

Build application sources in development/CI and deploy generated modules plus XML/package metadata and production dependencies. Server and Boss ship their own compiled runtime. The deployed consumer does not require the compiler when development compilation is disabled.

The reports package test installs real tarballs outside the source tree, hides the compiler executable, checks the production dependency tree, runs HTTP/worker/operator processes, and tests the production lockfile offline. See [release preparation](release.md) and the [API reference](reference.md).
