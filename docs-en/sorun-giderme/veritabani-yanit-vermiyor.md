# The database is not responding

[Türkçe](../../docs/sorun-giderme/veritabani-yanit-vermiyor.md)

When Easy2Patch cannot reach its own database (default name `Easy2Patch`) or the database server is overloaded, the interface shows a full-page status screen. This page explains how to recognize the symptom, how to tell the cause apart, what to look at on the SQL Server side and what to verify after an outage.

## Symptom

* A full-page status screen appears in place of the page in the interface; the same screen is also shown on the sign-in page. The screen contains the cause ("not responding / overloaded", "unreachable" or "sign-in failed"), the time of the last attempt and a countdown to the automatic retry. When the database responds again, the screen returns to the requested page by itself; you do not need to reload the page.
* Users who are not signed in do not see the server name or error details on the screen. The details are in the `Logs\Easy2Patch.Exceptions.log` file on the server and in the **Easy2Patch** log of Windows Event Viewer ([Location of the log files](gunluk-dosyalari.md)).
* API calls are answered with **HTTP 503** and the `db_unavailable` code instead of HTTP 500; the response has a `Retry-After` header.
* **6488** (Error, "Easy2Patch database unavailable") is written to the event log; the event contains the cause and a suggestion. When the connection recovers, **2490** (Information, "Easy2Patch database available again") is written and shows the duration of the outage. The event texts state the real cause clearly: "the database server is not responding", "unreachable" or "sign-in failed" ([Event catalog](../kayitlar/olay-katalogu.md)).
* Scheduled tasks do not start during the outage; tasks such as catalog download and report cache warm-up are skipped.

## Checking the state

This address, which does not require authentication, shows the database state of the application:

```
GET /api/v2/health/db
```

| Field | Meaning |
|---|---|
| `Status` | Overall status. |
| `CanConnect` | Whether the database can be connected to. |
| `Breaker` | State of the fast-fail circuit (open or closed). |
| `Cause` | Cause of the last error. |
| `RetryAfterSec` | Seconds left until the next attempt. |
| `LastCheckUtc` | Time of the last check (UTC). |

## Cause: overload, unreachability or sign-in

| On the screen / in the event | What it means | First place to look |
|---|---|---|
| **Not responding / overloaded** | SQL Server is reached and authentication is in progress, but the server cannot respond to requests in time. The connection handshake and post-login operations take seconds; errors such as "A severe error occurred on the current command" can be seen. | Server load, blocked sessions, wait types (queries below) |
| **Unreachable** | SQL Server cannot be connected to at all: the service is stopped or restarting, the name does not resolve, a firewall blocks it. During a restart, errors such as "Named Pipes ... error 40" are seen. | SQL Server service, network, 1433/TCP |
| **Sign-in failed** | The server is reached but the account is not accepted or has no access to the database. | SQL login, `db_owner` permission, computer account ([Requirements and permissions](../kurulum/gereksinimler-ve-izinler.md#6-sql-server)) |

## Checklist

1. **SQL Server service:** On the database server, verify that the service (`MSSQLSERVER` or the instance service) is **Running**. See the restart time with this query:

   ```sql
   SELECT sqlserver_start_time FROM sys.dm_os_sys_info;
   ```

2. **SQL Server ERRORLOG:** The default path is the `...\MSSQL\Log\ERRORLOG` file (in SQL Server Management Studio, **Management › SQL Server Logs**). Look for restart, low memory, "non-yielding scheduler", disk I/O delay or backup messages at the time of the outage.
3. **Windows logs:** Look at the **System** and **Application** logs in Event Viewer on the database server (disk, memory, restart, service errors).
4. **Scheduled maintenance and backup jobs:** Was a full backup, index rebuild, integrity check (`CHECKDB`) or another heavy job running at the time of the outage? Look at the SQL Server Agent job history.
5. **CPU, memory and disk:** Examine the server's performance counters for processor usage, available memory and disk latency (read/write milliseconds).
6. **Blocking and waits:** Use the queries below to see what the server is waiting for at that moment.

### Diagnostic queries

These queries require the **VIEW SERVER STATE** (**VIEW SERVER PERFORMANCE STATE** in SQL Server 2022 and later) permission in the DBA account. It is not required for the Easy2Patch account itself.

**Running requests and blocking:**

```sql
SELECT r.session_id, r.blocking_session_id, r.status, r.command,
       DB_NAME(r.database_id) AS database_name,
       r.wait_type, r.wait_time, r.cpu_time, r.total_elapsed_time,
       s.program_name, s.host_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process = 1
ORDER BY r.total_elapsed_time DESC;
```

If `blocking_session_id` is greater than zero, the request is blocked by another session; find the session at the head of the chain.

**Most waited wait types (since the last restart):**

```sql
SELECT TOP (15) wait_type, waiting_tasks_count, wait_time_ms,
       signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type NOT LIKE N'SLEEP%' AND wait_type NOT LIKE N'%QUEUE%'
  AND wait_type NOT IN (N'LAZYWRITER_SLEEP', N'XE_TIMER_EVENT',
      N'REQUEST_FOR_DEADLOCK_SEARCH', N'DIRTY_PAGE_POLL', N'BROKER_TO_FLUSH')
ORDER BY wait_time_ms DESC;
```

**Worker thread pool exhaustion (THREADPOOL):** In this state new connections cannot be processed even if they are accepted; sign-in takes long and times out.

```sql
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, work_queue_count
FROM sys.dm_os_schedulers
WHERE scheduler_id < 255;

SELECT wait_type, COUNT(*) AS waiting_tasks
FROM sys.dm_os_waiting_tasks
WHERE wait_type = N'THREADPOOL'
GROUP BY wait_type;
```

If `work_queue_count` is constantly greater than zero or there are tasks waiting on `THREADPOOL`, worker threads are exhausted.

**Memory grant waits:**

```sql
SELECT session_id, requested_memory_kb, granted_memory_kb,
       wait_time_ms, query_cost
FROM sys.dm_exec_query_memory_grants
WHERE granted_memory_kb IS NULL OR wait_time_ms > 0
ORDER BY requested_memory_kb DESC;
```

**Number of connections per application and machine:**

```sql
SELECT program_name, host_name, COUNT(*) AS connections
FROM sys.dm_exec_sessions
WHERE is_user_process = 1
GROUP BY program_name, host_name
ORDER BY connections DESC;
```

If the number of connections of an application is far above what is expected, it is the source of the load. If Easy2Patch shares the SQL Server instance with the SCCM site database, look for SCCM components in this list too ([Sharing the SQL Server instance](../kurulum/veritabani.md#sharing-the-sql-server-instance-with-other-databases)).

> [!NOTE]
> These queries only read. Before you end a session with `KILL`, verify what it is running and who owns it.

## What does Easy2Patch do during an outage?

* **Fast fail (circuit breaker):** If 3 connection-level errors in a row are received to the Easy2Patch database, the application does not send requests to SQL Server for about 15 seconds; this way the already loaded server is not pushed further and the screens show the status screen without long waits. After that, a single attempt is made about every 15 seconds; if it succeeds, the application returns to normal. Ordinary query errors do not open the circuit.
* **Background jobs** are not started while the circuit is open.
* **Settings are not replaced by defaults.** A default value is not used instead of settings that cannot be read from the database; the operation is skipped and retried later. For example, the catalog download does not give a "license user name or password is missing" error during an outage.
* **Short connection errors** are retried automatically a limited number of times while the connection is being established.
* **Catch-up after the outage:** Missed alert evaluations and in-app notifications are retried; a missed scheduled report round is run once after the outage ends.

## What to verify after an outage

1. See that **event 2490** was written and that the `CanConnect` value in the `GET /api/v2/health/db` response is true.
2. **Publish locks:** If a publish was running during the outage, the channel may have stayed locked. The lock is released by itself if no signal arrives for 30 minutes; if you do not want to wait, follow the steps on the [Publishing stayed locked](yayin-kilitli.md) page.
3. **Failed publishes:** On the **Logs › Publish** tab, find the **Failed** tickets at the time of the outage and publish the products again ([Publishing fails](yayin-basarisiz.md)).
4. **Audit chain:** Run integrity verification to confirm that the chain is intact ([Integrity verification](../kayitlar/butunluk-dogrulama.md)).
5. **License settings:** On the **Settings › Licensing** page, verify that the license account and settings are in place.
6. **Catalog sync and scheduled plans:** On the **Settings › Schedule** page, verify that the service is **Running**, and on the **Logs › Jobs** tab that jobs are running again ([Status of the Easy2Patch service](servis-durumu.md)).

## Preventing it from happening again

* Consider moving the Easy2Patch database to a SQL Server instance separate from the SCCM site database, or at least set a **max server memory** limit on the instance ([Sharing the SQL Server instance](../kurulum/veritabani.md#sharing-the-sql-server-instance-with-other-databases)).
* Move backup and maintenance jobs outside peak hours.
* Set up monitoring of SQL Server CPU, memory, disk latency and `THREADPOOL` waits.

If the problem persists, attach the information on the [Information to collect for support](destek-icin-bilgi.md) page, the relevant part of ERRORLOG and the `Easy2Patch.Exceptions.log` file.
