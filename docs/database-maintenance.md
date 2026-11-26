# Database maintenance

Azure SQL Database takes care of backups, patching and high availability. It does not rebuild your
fragmented indexes, refresh statistics on a table that only grows at the end, or clean up rows that your
application no longer needs. Those are recurring jobs, and they are not part of the dacpac.

## Why not in the dacpac

A dacpac describes a state; maintenance is an action on a schedule. A post-deployment script that
rebuilds indexes runs on every deployment and never in between, holds locks inside the deployment, and
makes the deployment slow and unpredictable. A stored procedure in the schema project is fine — the
*schedule* that runs it is not schema.

## Elastic Jobs

For Azure SQL Database, [Elastic Jobs](https://learn.microsoft.com/azure/azure-sql/database/elastic-jobs-overview)
is the native scheduler: an *elastic job agent* with its own job database runs T-SQL jobs on a schedule
against one or more target databases.

| Choice | Recommendation |
|---|---|
| Authentication | A user-assigned managed identity on the agent, added as a database user in each target with only the rights the job needs. No database credentials. |
| Target | A target group with the database, or the server (all its databases), or an elastic pool. |
| Job content | `EXEC` a stored procedure that lives in the schema project. The job then has one line, and the logic is versioned, reviewed and deployed with the schema. |
| Infrastructure | The agent, its job database and identity in the infrastructure code (Bicep or Terraform). The jobs, steps and schedules as an idempotent T-SQL script against the job database, run by the pipeline (`jobs.sp_add_job` when missing, `jobs.sp_update_job` otherwise). |
| Monitoring | `jobs.job_executions` in the job database: alert on failed executions and on jobs that did not run. |

Alternatives when Elastic Jobs does not fit: an Azure Automation runbook, a timer-triggered function, or a
pipeline on a schedule. They have the same shape: a scheduler outside the database that calls a
procedure inside it.

## Typical jobs

- **Index maintenance**: reorganise or rebuild indexes above a fragmentation threshold, with
  `ONLINE = ON` and `RESUMABLE = ON` so it can be paused and does not block the application. Use a
  well-known maintenance solution instead of writing your own, and keep its settings in source control.
  A table that fragments again within days of a rebuild usually needs a different
  [key](#sequential-keys-for-insert-heavy-tables), not more maintenance.
- **Statistics**: update statistics on large tables with ever-increasing keys, where automatic updates
  come too late.
- **Retention**: delete rows past their retention period in small batches (`DELETE TOP (5000) … WHERE …`
  in a loop), so a run never holds a large transaction.
- **CDC health**: run the [monitoring queries](../database/cdc/monitoring-queries.sql) and raise an
  alert when the capture lags or fails.

## Sequential keys for insert-heavy tables

Maintenance repairs fragmentation; the clustered key decides how fast it comes back. A random GUID
(`NEWID()`, `Guid.NewGuid()`) as the clustered key sends every insert to a random page: pages split and
are left half full, and an insert-heavy table is fragmented again days after a rebuild — with more log,
more I/O and a buffer pool full of pages that each hold a few new rows. An ever-increasing key appends
at the end instead.

| Option | Good | Watch out |
|---|---|---|
| Sequential GUID, generated in the application | The id exists before the insert, so an aggregate can create its own identity; unique across databases | It must follow SQL Server's `uniqueidentifier` sort order, which compares the *last* bytes first. EF Core's `SequentialGuidValueGenerator` does; `Guid.CreateVersion7()` is ordered as a string, not in SQL Server's order, so it fragments like a random GUID. Use one generator instance per process |
| `NEWSEQUENTIALID()` as the column default | Ordered, no application code | Only as a default, so the application learns the id after the insert. After a restart or failover the sequence can start from a lower value |
| `IDENTITY` or a `SEQUENCE` | Narrow (4 or 8 bytes), so every nonclustered index is smaller too | Assigned by the database (a `SEQUENCE` can hand out ranges in advance); not unique across databases; reveals volumes when exposed |

Things to know:

- EF Core already uses a sequential generator for `Guid` keys it generates itself. A domain model that
  assigns `Guid.NewGuid()` in a factory bypasses it — inject a sequential generator there instead.
- Every insert now goes to the last page. Under very high concurrency that page becomes a hot spot
  (`PAGELATCH_EX` waits); `OPTIMIZE_FOR_SEQUENTIAL_KEY = ON` on the index mitigates it.
- Statistics on an ascending key go stale at the end of the range; see the statistics job above.
- A new generator does not repair existing rows. Rebuild the index once after the switch; the column
  stays `uniqueidentifier`, so the GUID options need no schema change.
- A random GUID can stay the primary key if it is not the clustered index: `PRIMARY KEY NONCLUSTERED`,
  and a clustered index on an ordered column such as a creation time or an identity column.

How a domain model creates its ids is covered in
[entities and identity](https://github.com/iverburgh/ddd-dotnet-playbook/blob/main/docs/entities-and-value-objects.md#entities-defined-by-identity)
in the Domain-Driven Design playbook.

## Timeouts for long-running jobs

ADO.NET and EF Core time out a command after 30 seconds by default. A cleanup or maintenance procedure
on a growing table crosses that one day. Set a timeout for that operation only, from a measured
duration with headroom — on the command, or on a context instance that you reset in a `finally` — not a
higher default for the whole application. A longer timeout also lets the job hold its locks longer;
batching the work is often the better fix. Alert on durations that approach the timeout, not only on
the timeout itself.

## Watch the transaction log

Maintenance writes a lot of log: an index rebuild logs the whole index, a large delete logs every row.
With [change data capture](cdc-and-schema-changes.md) enabled, the log cannot be truncated until CDC has
read it all. Run maintenance in a quiet window, in batches, one large table at a time, and keep the
log-use alert in place.

## Record impact and progress

A maintenance procedure logs what it does: every command with its start, end and status, in a table
(most maintenance solutions have an option for it). A run that stopped halfway — a time-limited elevated
role that expired, a failover, a cancelled session — then shows how far it got and can be resumed,
instead of silently leaving work undone. Run it in what-if mode first to see what it will do, and record
its impact per run (duration, CPU, I/O, log use), so the next run can be planned in a window with room
for it.

## Learn from incidents

Every database incident is a chance to make the next one impossible, or at least visible earlier. In a
blameless post-mortem, look for what would have caught it, and add it: a check in the pipeline, a test,
an alert, a line in the documentation or the [agent instructions](copilot-instructions.md). The offline
CDC check in this playbook exists because of [such an incident](cdc-and-schema-changes.md#the-incident-to-avoid).
Write the lesson down where the next person who changes the database will find it — in the pitfalls,
the instructions, the runbook — not only in the incident report.
