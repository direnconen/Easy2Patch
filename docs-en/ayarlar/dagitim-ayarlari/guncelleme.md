# Update deployment (WSUS)

[Türkçe](../../../docs/ayarlar/dagitim-ayarlari/guncelleme.md)

The **Settings › Deployment Settings › Update** page decides which synchronization and cleanup steps run after a publish to WSUS. You select each step separately for **Service** (scheduled publishes run by the service) and **Manual** (publishes started from the screen). The **Select all** row turns all the steps in a column on or off together.

![Update deployment (WSUS) settings](../../../docs/.gitbook/assets/ayarlar-guncelleme.png)

| Option | Default | Description |
|---|---|---|
| **Trigger synchronization** | Service and manual: off | After publishing finishes, starts synchronization of the SCCM software update point with WSUS, so published updates appear in SCCM without waiting for the next scheduled synchronization. Synchronization starts only if that publish sent at least one update to WSUS (or if the synchronization trigger of the previous publish failed). If all updates in the plan are already in WSUS, there is no synchronization and no wait before it. You do not need this if you use a standalone WSUS. |
| **Delete obsolete updates** | Service and manual: on | After publishing, cleans up in WSUS the old updates that are superseded by a newer version, so that old versions are not offered to clients. |
| **WSUS cleanup** | Service and manual: on | Runs the WSUS server cleanup after publishing (removes unused updates and files). It can take a long time on large servers. |

## Desktop shortcut

| Field | Default | Description |
|---|---|---|
| **Desktop shortcut** | Leave as is | **Leave as is**: whatever the installer does happens. **Remove**: the shortcuts that the installer puts on the desktop are deleted after the update is installed. **Create**: if the installer does not create one, a shortcut is put on the public desktop. You can change it per product with **Custom settings**. The change applies to new publishes and new versions; already published products need **Resend**. Rules: [Desktop shortcut](../../yazilim-yonetimi/ozel-ayarlar.md#desktop-shortcut). |

Because there is no uninstall through WSUS, the option applies only at installation. With the new version of DT Tool, WSUS updates that close a process or ask the user before installation are republished once in the next publish run.

## Cleanup interval

| Field | Default | Limits | Description |
|---|---|---|---|
| **Cleanup interval (hours)** | 24 hours | 1–168 | During a WSUS publish run, the **Delete obsolete updates** and **WSUS cleanup** steps run only if that run published something to WSUS or if at least this much time has passed since the last cleanup. With the default, cleanup runs at most once a day. It applies to the steps selected above; if both steps are off, the field is disabled. |

A run that publishes nothing to WSUS (for example, all updates in the plan are already published) does not repeat these steps until the interval has passed, so plans that run often do not do a long server cleanup in every run. When a new update is published, the cleanup interval is not awaited.

Cleanup is evaluated only in a **full** publish run. Cleanup also does not run in scheduled runs that are skipped because nothing changed ([A run is skipped if nothing changed](../../yazilim-yonetimi/zamanlanmis-plan.md)). Therefore cleanup runs at least once every **Settings › General Settings › General › Full publish check interval**. For example, if this interval is 168 hours and nothing changes, cleanup runs once a week even if the cleanup interval is 24 hours.

If the update list in WSUS cannot be read at the start of publishing (connection or permission error), publishing stops and no update is sent. The same updates are not sent again without knowing which updates are already published. Event 5108 is written to the event log; check the WSUS connection and start publishing again.

## Recommendations

* On large WSUS servers, **WSUS cleanup** can make publishing take noticeably longer. In that case you can leave cleanup on only in the **Service** column (in plans that run at night) and turn it off in the **Manual** column.
* If you work with SCCM and want published updates to appear in SCCM right away, turn on **Trigger synchronization**.
* To close old versions that are still live in WSUS for a single product, use the close old versions action in the product details ([Closing old versions in WSUS](../../yazilim-yonetimi/wsus-eski-surumler.md)).
