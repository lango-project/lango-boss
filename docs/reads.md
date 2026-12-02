# Job status and results

Reads are synchronous Lango calls in the current handler's database and token scope. Configure the queue provider through `Boss.configure(builder)` for HTTP or `Boss.executor(settings)` for internal execution. Callbacks inherit the same context. No separate management connection, HTTP endpoint, or implicit administrator identity is created.

## Owner access

```lango
reportStatus(input)
    context queue
    return queue.get(input.jobId)
```

`queue.get(jobId)` returns a status/result map or null. Reading requires all of:

- A version-1 Boss record for this application.
- A user source with the same client ID, user ID, and grant ID as the current token. Absent identity fields must match too.
- A target still registered on that path and physical queue.
- The target's policy and authentication-freshness conditions, evaluated against the current token.

Job IDs are not access credentials. Logging out, changing users on the same client, or changing grants does not transfer access to the previous identity's jobs. Anonymous jobs belong to the anonymous client context; logging in does not automatically transfer those jobs to the new authenticated identity. System jobs are available through authorized management reads, not owner reads. A management policy does not bypass ownership in `queue.get()`.

Invalid, missing, expired, ambiguous, foreign, and inaccessible job IDs all return null without identifying which condition applied. Closed database scopes and failed transactions throw instead of returning an apparent "not found" result.

The scope's token must already represent the application's trusted authorization decision. Boss does not know application user/grant tables or invoke HTTP Validate/guard itself. HTTP applications must perform their normal live ban, revocation, and authorization checks before exposing reads. Internal Executor calls already perform their configured live identity preparation on each attempt. A retained queue object must not be reused in another request.

## Management access

Import the package namespace for management reads:

```lango
import js "@lango-project/lango-boss" as boss

listJobs(input)
    return boss/jobs({
        queue: input.queue
        path: input.path
        state: input.state
        limit: input.limit
        cursor: input.cursor
    })

jobDetail(input)
    return boss/job(input.jobId)
```

These are package functions; `Boss(directory)` remains the producer lifecycle object. They use the current queue context and require the token's explicit `boss.manage` policy on every call. The policy does not grant itself and cannot be supplied in list options. A system identity must also be assigned it explicitly by the application identity provider.

Management denial throws before looking up a record. Boss does not choose an HTTP status or create a login challenge; the application handles that boundary. Authorized `boss/job(id)` returns null for a missing or invalid ID. It can inspect historical jobs whose route has since been removed, but never another application's records.

## Return maps

Every job summary contains:

| Field | Meaning |
| --- | --- |
| `id` | Job UUID. |
| `queue` / `path` | Physical queue and stored internal target path. |
| `state` | Native `created`, `retry`, `active`, `completed`, `cancelled`, or `failed`. |
| `retryCount` / `retryLimit` | Native retry metadata; retry count is not a count of successful handler invocations. |
| `createdAt` / `startAfter` | UTC timestamps as strings, preserving PostgreSQL microseconds. |
| `startedAt` / `completedAt` | UTC timestamp strings or null when unset. |

Owner and management detail add `resultAvailable`, `result`, and `error`:

- `resultAvailable` is true only for a completed job with a recognized stored result envelope. `result` preserves null, false, numbers, strings, arrays, and maps.
- A queued job and a completed job without a recognized stored result both have `resultAvailable: false`. Do not infer result availability from null alone.
- A terminal controlled failure can return `error: { code, permanent }`. Native exception messages, stacks, and unrecognized output formats are not exposed. Other cases have `error: null`.

Management detail additionally returns stored `input` and a `source` map restricted to identity references (`kind`, `clientId`, `userId`, `grantId`, `identity`). Owner detail omits both fields. Lists contain only summaries: they do not select input, output, or source payloads from PostgreSQL. There is no `output` field in the public contract.

Management input/result data can contain application secrets; expose detail only through appropriately authorized application flows. These reads do not redact application-defined JSON fields or automatically emit a management-access audit record.

## Filters and pagination

`boss/jobs(options)` accepts only the following optional fields:

| Option | Default | Meaning |
| --- | --- | --- |
| `queue` | null | Exact physical queue name. |
| `path` | null | Exact stored target path. |
| `state` | null | One supported native state. |
| `limit` | 50 | Integer from 1 to 200. |
| `cursor` | null | `nextCursor` returned by a previous page. |

It returns `{ items, nextCursor }`. Null `nextCursor` means there was no further row when the page was read. There is no total count or offset option. Unknown fields and invalid bounds/cursors throw. Filter values are bound SQL parameters, not SQL fragments.

Ordering is newest first by exact creation timestamp, UUID, and queue name. A cursor carries that position rather than requiring its original row to still exist, so retention or deletion of the anchor does not break traversal. Equal timestamps are disambiguated by the remaining keys. The cursor is bound to the application and the queue/path/state filter values; preserve those filters on following pages. The page size may change.

Cursors are opaque navigation data, not secrets, signatures, or authorization grants. Authorization is checked again for every page. They do not hold a database snapshot: newly inserted jobs ahead of the cursor appear on a fresh traversal, while concurrent state changes and deletion can change which later records match.

## SQL and lifecycle

Reads use the queue context's existing PostgreSQL scope, including its transaction. A handler can read its own uncommitted submission; rollback removes that job. Queries explicitly qualify the application schema and leave the application's `search_path` unchanged. No transaction is implicitly started or committed by reading.

Scope checks happen on every call. Reusing a sender after its request/job scope closes throws `DatabaseScopeClosed`; a failed/rollback-only transaction is also rejected. Database failures propagate, rather than being disguised as an empty list or null.

The SQL adapter targets the pinned pg-boss schema. These internal table queries are not an application extension API. See [management](management.md) for retry, cancel, queue/schedule operations, and transactional mutation auditing. Read-access audit logging remains application-managed.

Page limits bound returned summaries, not database scan cost. Large histories and frequent status polling still need query-plan/index measurements for the application's workload; this step does not add a secondary status registry or performance benchmark.

## Verification

```sh
LANGO_TEST_POSTGRES='postgresql://user@127.0.0.1/test_database' npm run test:reads
```

The real PostgreSQL tests use Executor's actual token/provider/database lifecycle. They cover identity changes, grants, permission loss and freshness, anonymous/system boundaries, foreign records, safe result projection, package management functions, page bounds, exact timestamp ordering, deleted cursors, transaction visibility, unchanged application schema lookup, and stale scope rejection. They are also part of `test:postgres`.
