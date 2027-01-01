# Data states on cards and lists

[Türkçe](../../docs/sorun-giderme/veri-durumlari.md)

Dashboard cards, the product lists of channel pages, CVE, reports, environment score and settings screens show data in one of four states. The appearance on screen distinguishes whether the data is really empty or could not be read.

| State | On screen | Meaning | What to do |
|---|---|---|---|
| **Loading** | Gray skeleton lines or a spinning icon | Data is being requested. No number or "empty" text is shown. | Wait. |
| **Empty** | A text such as "No third-party installs found in the inventory", "No data to show" | The source was read successfully and there really are no records. | If you expect data, check that the inventory job of the source is running (**Settings › Schedule**). |
| **Could not be read** | Warning icon and "**{connection}** could not be read: **{reason}**" with a **Try again** button | The data could not be read. This state does not mean "empty" or "0". | See the reason table below, then press **Try again**. |
| **Old data** | The data is shown faded. Above it, "Last updated: {time}" and "updating…" or "Could not refresh: {reason}" appears. | The last successful result is shown. A refresh is in progress or has failed. | If it says "updating…", wait. If it says "Could not refresh", look at the reason. |

## Connection and reason

The "could not be read" and "Could not refresh" texts give the connection that could not be read and the reason by name.

| Connection | What was being read |
|---|---|
| **Easy2Patch database** | Dashboard calculations, inventory copies, CVE records, score snapshots |
| **SCCM** / **WSUS** / **Intune** | Information read live from the channel's own source |
| **Easy2Patch server** | The browser could not reach the server at all: the network connection is lost or the application pool is restarting |

| Reason | Meaning | What to do |
|---|---|---|
| not responding (overloaded) | The server is reached but no response arrives in time. The connection or command timed out. | Look at the CPU, memory and disk load of SQL Server. Right after an upgrade, the first calculations can take long. [Slowness](yavaslik.md) |
| unreachable | The server could not be found or there is no network connection. | Check the SQL Server service and the network connection. [The database is not responding](veritabani-yanit-vermiyor.md) |
| sign-in refused | The server refused the sign-in or to open the database. | Check the SQL login permission of the application pool account. |
| session or permission refused | The session expired or your role has no permission for this data. | Sign in again. If the problem continues, check the role permissions. |
| unexpected error | Another error occurred. The server's own message is shown. | On the **Logs › Errors** tab, look at the record of the same time (dashboard events 4460, 6460). |

If the Easy2Patch database cannot be reached at all, cards do not show warnings one by one. Instead, the **database is not responding** status screen that covers the whole interface opens (HTTP 503 `db_unavailable`).

## Dashboard: "Third-party patch compliance" card

The calculation of this card is heavy (the whole installation inventory is read). It is recalculated in these cases:

- when a new version is installed,
- when the inventory job finishes,
- when the catalog matches change.

If the recalculation cannot read the inventory under load, the card shows the last successful calculation. The card fades and the time of the last calculation is written above it. It does not say "no installs found". The calculation is retried within one minute at the latest. If there was never a successful calculation before, the card shows the "could not be read" state.

A calculation whose inventory could not be read is written neither to the persistent cache of the dashboard nor to the remediation history. This way no false "0 vulnerabilities / all closed" point appears on the "Remediation" chart. The "Patch compliance & vulnerability risk" component of the environment score does not drop to 0 with such a calculation either. In this case, a `güncellik.sccm: HATA …` or `RiskSnapshot: HATA …` line appears in the summary of the Worker task.

## Pending work numbers

The "failed publish" and "in scope but not deployed" numbers are counted from the product list of each licensed channel. If the list of a channel cannot be read, the numbers are shown as **—**. Below them, it says which channel list could not be read. If the last publish record cannot be read, "The data could not be read" is shown instead of "Nothing published yet".

## Environment score

If the score snapshot cannot be read, the last calculated score is shown faded with the time it was calculated. If no score could be read at all when the screen opens, the card says "Easy2Patch database could not be read: {reason}". The score itself is refreshed in the next scheduled calculation.
