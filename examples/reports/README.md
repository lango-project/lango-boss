# Reports example

A small loopback JSON service demonstrates the complete Boss path:

1. Server assigns a browser/client identity during Register and the application records its observed IP/User-Agent.
2. The client can submit up to three reports per minute and read only its own job results.
3. A separate Boss worker resolves live client authority and processes the queue.
4. `jobs.xml` creates a report every minute under the explicit `job_user` system profile.
5. A local operator CLI performs authorized reads, retry/cancel, pause/resume, and transactional auditing.

This example deliberately has no login endpoint. HTTP clients are anonymous user sources with a limited `reports` capability. `userId` and `grantId` are not fabricated, and no identity or system profile is accepted from request input. For authenticated users, connect the identity provider to the application's real user/grant service, as in Lango Server's security example. `operator` is a trusted local-host tool with database access, not a public administrative HTTP route.

## Install and copy

Requires Node.js 24+, PostgreSQL, Lango Boss 0.1.0, and Lango Server 0.2.4+. Use a dedicated development database: setup creates `boss_demo_clients` and `boss_demo_reports`, and Boss creates its application-specific schema.

After the packages have been published:

```sh
mkdir reports-demo
cd reports-demo
npm install @lango-project/lango-boss@0.1.0 @lango-project/lango-server@^0.2.4
cp -R node_modules/@lango-project/lango-boss/examples/reports ./app
cd app
```

In PowerShell, use `Copy-Item node_modules/@lango-project/lango-boss/examples/reports app -Recurse` instead of `cp -R`.

The package includes `dist/`; running this copied example does not require the Lango compiler. Runtime packages resolve from the parent installation. To edit and rebuild its Lango sources later, run `npm install` and `npm run build` inside `app` to install the development compiler there. Before publication, use the tested local archives described in the [release guide](../../docs/release.md).

## Configure and initialize

In each terminal, provide the same database URL. The HTTP process also needs a random signing key; do not use a fixed example key:

```sh
export BOSS_DEMO_DATABASE_URL='postgresql://user:password@127.0.0.1/reports_demo'
export BOSS_DEMO_JWT_KEY="$(openssl rand -hex 32)"
npm run setup
npm start
```

PowerShell environment variables use `$env:BOSS_DEMO_DATABASE_URL = '...'` and `$env:BOSS_DEMO_JWT_KEY = '...'`; supply a securely generated key of at least 32 characters.

The service binds `127.0.0.1:3000`, as configured in `deploy.xml`. Setup is idempotent and does not erase existing reports or client state. Keep the application's package name stable because it determines Boss's schema.

In a second terminal, from the same `app` directory, set `BOSS_DEMO_DATABASE_URL` and run:

```sh
npm run worker
```

The worker and operator do not need `BOSS_DEMO_JWT_KEY`; they use HTTP-free execution. HTTP signing credentials can remain with the HTTP process.

## Submit and inspect

Open a client identity and copy the `x-lango-token` response header:

```sh
curl -i http://127.0.0.1:3000/whoami \
  -H 'Content-Type: application/json' -d '{}'
```

Then use that exact token for submission and polling:

```sh
export TOKEN='the-x-lango-token-value'
curl http://127.0.0.1:3000/submit \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"message":"Hello from the queue"}'
```

The response is `{ "jobId": "..." }`. Read it with:

```sh
curl http://127.0.0.1:3000/status \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"jobId":"the-returned-id"}'
```

When completed, `resultAvailable` is true and `result` contains the message and the original client ID. A different client, including a request without the original token, sees null for this job. If a response supplies a newer `x-lango-token`, retain it for subsequent calls. There is no automatic retry of HTTP submissions.

The fourth submission in a minute returns `429 SubmissionLimit`; invalid/overlong messages return `400`. Every request and execution attempt checks the current client row. Setting `banned=true` or `can_submit=false` in `boss_demo_clients` rejects further HTTP access and prevents that client's queued work from executing.

## Operator workflow

In another local terminal, set only `BOSS_DEMO_DATABASE_URL`:

```sh
npm run operator -- jobs
npm run operator -- job JOB_ID
npm run operator -- queues
npm run operator -- schedules
npm run operator -- pauseQueue reports
npm run operator -- resumeQueue reports
npm run operator -- pauseSchedule minute-report
npm run operator -- resumeSchedule minute-report
```

To demonstrate manual retry, submit `{ "message": "Retry me", "failOnce": true }`. The first attempt rejects permanently with `DemoFailure`; it does not consume automatic retries. Then run:

```sh
npm run operator -- retry JOB_ID
npm run operator -- job JOB_ID
```

The next attempt runs under the original client, not `operator`. This system profile has only `boss.manage`, while `job_user` has only `reports`. The shared identity function defines both profiles explicitly.

`npm run operator -- cancel JOB_ID` requests cancellation. Queue pause stops new fetches while submission can continue. Schedule pause does not cancel previously emitted jobs. See the [management guide](../../docs/management.md) for transaction, cancellation timing, and audit semantics. Operations write actor/outcome metadata into the application's `lango_management_audit` table.

## Files and transaction boundaries

`routes.xml` defines internal jobs; `app.lango` builds the three HTTP endpoints and Register/middleware wiring. `/operator` is an internal target only and is not an HTTP endpoint. `deploy.xml` is shared by producer, worker, setup, and operator.

Submission updates its client quota and enqueues in one Lango SQL transaction. Report generation uses the job ID as an idempotency key and commits its report before queue settlement. A replay of the same job cannot insert a second report. Distinct submissions are distinct jobs; no global message deduplication is implied.

The published `jobs.xml` uses a one-minute cron. Change its revision when changing effective definitions. The package smoke test accelerates this to second precision only in its isolated test copy.
