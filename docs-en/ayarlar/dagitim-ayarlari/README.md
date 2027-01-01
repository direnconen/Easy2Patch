# Deployment settings

[Türkçe](../../../docs/ayarlar/dagitim-ayarlari/README.md)

The **Settings › Deployment Settings** group holds the **default** values that decide how published products are created and deployed on the target systems. You can change these values for individual products with **Custom settings** ([Custom settings](../../yazilim-yonetimi/ozel-ayarlar.md)).

| Page | Channel | License | What you configure |
|---|---|---|---|
| [Process Conflict](process-cakismasi.md) | All channels | All valid licenses | What happens if the application to be updated is open |
| [Update](guncelleme.md) | Updates (WSUS) | All valid licenses | WSUS synchronization and cleanup steps after publishing |
| [Application](uygulama.md) | Applications (SCCM) | Advanced, Enterprise, Demo | SCCM application, content and deployment defaults |
| [Intune](intune.md) | Intune Applications / Updates | Enterprise, Demo | Intune assignment defaults and categories |
| [CVE-based automatic publishing](cve-tabanli-otomatik-yayin.md) | WSUS, Intune, SCCM (optional); WSUS and SCCM on Advanced | Advanced, Enterprise, Demo | Automatic publishing by CVE threshold and KEV list, live impact preview, dry run |
| [Ring publishing](halkali-yayin.md) | Applications (SCCM), Intune | Advanced / Enterprise, Demo | Setting resolution order in ring deployment, windows, per-ring deployment settings, impact preview thresholds |

The strip at the top of the channel pages shows the state of the connection to the target system: "Testing the connection" while the connection is being tested (with the last known state next to it after Easy2Patch restarts), "Connection succeeded · SCCM · site code · server" if it succeeds, and "Connection failed · … · Check the connection settings" if it fails. If the connection to the target system is not defined yet, the strip shows **Connection not defined · SCCM** (or WSUS, Intune) in yellow. In that case the pickers that are read from SCCM or Entra ID also show the same warning instead of a list. The **Connection settings** link opens the related connection page ([Connection not configured](../../sorun-giderme/baglanti-yapilandirilmamis.md)).

## Permissions

| Page | Roles that can make changes |
|---|---|
| Process Conflict | Administrator, Application Manager, Update Manager, Intune Manager |
| Update | Administrator, Update Manager |
| Application | Administrator, Application Manager |
| Intune | Administrator, Intune Manager |
| [CVE-based automatic publishing](cve-tabanli-otomatik-yayin.md) (`settings.deployment.cveautopublish.view` / `.write`; Advanced, Enterprise and Demo) | Administrator, Application Manager, Update Manager, Intune Manager; each role changes only the box of its own channel (WSUS: Update Manager, Intune: Intune Manager, SCCM channel: Administrator only); Read-Only can only view |
