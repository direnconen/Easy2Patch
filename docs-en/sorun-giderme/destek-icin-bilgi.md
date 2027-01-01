# Information to collect for support

[Türkçe](../../docs/sorun-giderme/destek-icin-bilgi.md)

Adding the information below when you open a support request helps solve the problem quickly. The support contact information is in the **Support** section of the **About** page.

## In every request

| Information | Where from |
|---|---|
| Easy2Patch version | **About › Version** (also shown at the top of the left menu) |
| Version of the Easy2Patch service and whether there is a "Different version" warning | **About** |
| Database schema version | **About** or **Settings › General Settings › Maintenance** |
| Component states | Screenshot of the **About › Components** list |
| License type and machine ID | **License** page (with the **Copy** button) |
| When the problem started and what you did when it occurred | You |
| Screenshot that shows the problem and the full text of the message on screen | You |

## By problem

| Problem | What to add |
|---|---|
| Publish failed | Screenshot of the related ticket on the **Logs › Publish** tab and the messages of the failed products (**Copy**); product name and channel. |
| Application error | Details of the related error on the **Logs › Errors** tab (including the stack trace). |
| "The operation could not be completed (ID: …)" message | The ID in the message and the time of the error. The technical details of the error are not written to the screen; they are in the server log (**Logs › Errors**, `Easy2Patch.Exceptions.log`) with the same ID. For record errors, only the type of the cause is shown on screen: value too long, the same record already exists, the record is used by other records. |
| Scheduled job problem | The run history of the job on the **Logs › Jobs** tab. |
| Connection problem | The text of the **Test** result on the related connection page (do not share passwords and keys). |
| Startup / installation problem | `Logs\stdout_*.log`, the related records in Event Viewer, the output of the setup program. |
| General | Copies of the channel logs in the `Logs` folder (`Easy2Patch.Application.log`, `Easy2Patch.Update.log`, `Easy2Patch.IntuneApplication.log`, `Easy2Patch.IntuneUpdate.log`), the Microsoft Store log (`Easy2Patch.Store.log`), `Easy2Patch.General.log`, `Easy2Patch.Exceptions.log` and the service files (`Easy2Patch.Worker.*.log`) that cover the time the problem occurred. |

## If a more detailed log is needed

If the support team asks for a more detailed log:

1. On the **Settings › Logging & Integrations › Log settings** page, set only the level of the related component to **Debug** (for example **Publishing (SCCM)**), and if needed turn on **Write SQL queries**.
2. Reproduce the problem.
3. Copy the log files.
4. **Restore the settings** (level Information, SQL details off). Detailed logs left on slow down the system ([Slowness](yavaslik.md)).

> [!WARNING]
> Sensitive values are masked in the logs by default. Do not turn off the **Mask sensitive fields** setting, and do not write passwords, client secrets, license account passwords or similar information in a support request.
