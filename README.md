# Lango Boss

PostgreSQL-backed jobs and queues for Lango applications, built on pg-boss.

This package is under development. Transaction-aware submission, worker execution with live authorization and retry, revision-controlled scheduling, retention cleanup, status/result reads, and audited job/queue/schedule management are implemented. HTTP-free execution uses Lango Server's Executor. A compiled reports example and compiler-free package checks are included; broader failure-injection and workload coverage remain separate hardening work.

Requires Node.js 24 or later. Source and tests are written in Lango; generated JavaScript is emitted under `dist/`.

`npm run build` preserves existing output for incremental compilation.
`lango.build.json` compiles the library, transaction entry points, CLI and reports
example in one compiler process, sharing modules within each output group.
`npm run clean` removes `dist/` and `examples/reports/dist/`;
`npm run build:clean` cleans and rebuilds them. `npm pack` and `npm publish`
automatically use the clean build to exclude obsolete generated modules.

Start with the [step-by-step guide](docs/guide.md), [API reference](docs/reference.md), or [working reports application](examples/reports/README.md).

## Configuration

Use the same application directory and `deploy.xml` as Lango Server. Boss does not have a separate database connection setting and requires PostgreSQL.

```xml
<deploy>
    <database type="postgresql" connectionEnv="APP_DATABASE_URL"/>
</deploy>
```

The application needs a `package.json` with a nonempty, stable `name`. Define internal targets in `routes.xml`:

```xml
<routes>
    <job path="/reports/create"
         module="@app/reports"
         handler="createReport"
         queue="reports"
         policy="login"/>
</routes>
```

These targets are separate from HTTP endpoints. Module names resolve from the application or included route package. Job paths must be exact. Groups and route includes preserve Server's module and policy inheritance.

An optional `jobs.xml` describes schedules:

```xml
<jobs identity="job_user" revision="1" timeZone="UTC">
    <defaults retryLimit="3" retryDelay="10" retryBackoff="true"
              retryDelayMax="300" expireInSeconds="900"
              failedRetentionSeconds="604800"/>
    <job name="daily-report" path="/reports/create" cron="0 3 * * *"
         timeZone="Europe/Istanbul" missed="once">
        <data><![CDATA[{"reportType":"daily"}]]></data>
    </job>
</jobs>
```

`identity` names an application-defined system identity, not a PostgreSQL role. Worker startup verifies each scheduled identity/target pair through the live identity provider before activating cron. Authorization is checked again on every execution attempt.

`revision` is required and must increase when the effective schedule definitions change. Older revisions and conflicting definitions at the same revision fail startup. See [scheduling](docs/scheduling.md) for reconciliation, downtime, and deployment rules.

## Check configuration

After building the package:

```sh
node dist/cli.mjs check /path/to/application
```

The installed command is `lango-boss check /path/to/application`. It checks configuration without connecting to PostgreSQL or executing handlers. Invalid configuration exits with status 1. The report contains counts, not database credentials or job data.

Library usage:

```lango
import js "@lango-project/lango-boss" as boss

inspect(directory)
    config = boss/loadConfiguration(directory)
    return {
        application: config.application
        jobs: config.targets.length
        schedules: config.schedules.length
    }
```

The returned `database` includes credentials resolved from the environment. Do not log or return the complete configuration to clients.

## Development

```sh
npm install
npm test
```

See [producer integration](docs/producer.md) for `Boss.start()`, HTTP/job queue contexts, and synchronous `queue.send(path, input)`.

See [worker execution](docs/worker.md) for embedding a consumer or running it independently:

```sh
lango-boss worker /path/to/application --identity-module @app/identity --identity-handler resolveExecutionIdentity
```

See [retention cleanup](docs/retention.md) for failed-job expiry, cleanup intervals, and concurrency behavior. Cleanup runs with Worker, including when there is no `jobs.xml`.

See [status and results](docs/reads.md) for owner-scoped `queue.get(id)`, management `boss/jobs(options)` and `boss/job(id)`, and bounded cursor pagination.

See [management](docs/management.md) for retry/cancel, queue and schedule inventory, persistent pause/resume, active execution interruption, and transactional audit records. Every management call requires `boss.manage` in the current trusted token scope.

Run the PostgreSQL integration suite against an isolated test database:

```sh
LANGO_TEST_POSTGRES='postgresql://user@127.0.0.1/test_database' npm run test:postgres
```

It creates and removes uniquely named application schemas and checks real commit/rollback visibility through a separate database connection.

This version requires Lango Server **0.2.4+**, including `Builder.loadDeployment()`, `withDatabase`, and HTTP-free execution/authorization hooks. Version 0.2.3 does not contain these additions.

See [release preparation](docs/release.md) for local archive installation, `stage:server`, the production-only package smoke test, and publication order. The smoke test runs outside the checkout without the compiler or a `lango` executable and also validates the production lockfile with offline `npm ci`.

Publish the tested Server archive before Boss; the lock integrity matches that exact artifact. Registry installation after publication is a separate verification step. No global npm link is required.
