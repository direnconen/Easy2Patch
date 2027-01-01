# SCCM/WSUS helper and API address

[Türkçe](../../docs/sorun-giderme/sccm-wsus-yardimcisi.md)

SCCM and WSUS operations are performed through the **SCCM/WSUS helper** that runs under the Easy2Patch site. The helper runs from the `ConfigMgr` folder in the site folder as the `/ConfigMgr` and `/WSUS` applications in IIS and uses its own application pool ([Site folder, IIS and Easy2Patch service](../kurulum/site-klasoru-ve-iis.md)).

## Symptom: SCCM or WSUS operations return HTTP 500

* Connection test, publish, sync or the list of objects on the target returns an error.
* The message contains "The WSUS helper API could not be reached", "WSUS helper API call failed" or HTTP 500.
* The `https://<Easy2Patch address>/ConfigMgr/` address returns an error in the browser, or it opens but every operation returns 500.

### Most common cause: 32-bit application pool

If the **Enable 32-Bit Applications** setting of the helper's application pool is **True**, the helper starts but all SCCM / WSUS operations end with HTTP 500. The helper runs only in **64-bit**.

**Solution:**

1. Open IIS Manager and select the helper's pool under **Application Pools** (`ConfigMgr` in a standard installation; the pool used by the `/ConfigMgr` and `/WSUS` applications).
2. In **Advanced Settings**, set **Enable 32-Bit Applications** to **False**.
3. Recycle the pool and try the operation again.

The **CLR version** of the pool must also be **v4.0** (the main Easy2Patch pool runs with "No Managed Code"; do not confuse the two).

### Other causes

| Cause | Solution |
|---|---|
| The pool identity has no rights in SCCM / WSUS | Add the pool identity to the SMS Admins and WSUS Administrators groups; grant WMI / DCOM permissions ([System requirements](../baslarken/sistem-gereksinimleri.md)). |
| The WSUS administration API cannot be initialized (the WSUS **Test** button says "The WSUS administration API could not be initialized on this Easy2Patch server"; in older versions "The type initializer for 'Microsoft.UpdateServices.Internal.Constants' threw an exception") | At startup the API reads the WSUS setup key (`HKLM\SOFTWARE\Microsoft\Update Services\Server\Setup`). **If the Easy2Patch server is the WSUS server itself**, add the helper pool identity to the local **WSUS Administrators** group: `net localgroup "WSUS Administrators" "IIS AppPool\ConfigMgr" /add` (if you assigned an account to the pool, type that account). In this case, adding the computer account (`DOMAIN\SERVER$`) is not enough. **If WSUS is on another server**, install the API on this server with `Install-WindowsFeature UpdateServices-API`. In both cases, then recycle the ConfigMgr pool in IIS (or run `iisreset`); the error stays cached until the pool restarts. |
| The helper is on a different server | Change the **API address** to the address of that server (see below). |

## SCCM console

SCCM operations use the files of the Configuration Manager console. These files are not in the Easy2Patch package; setup finds the console on the server and links the helper to it. If you use only WSUS or only Intune, the console is not required.

| Message | Meaning | Solution |
|---|---|---|
| "The Configuration Manager console is not installed on the Easy2Patch server." (event **3823**) | There is no console on the server. | Install the console on the Easy2Patch server, then run the script below. |
| "The Configuration Manager console is installed, but Easy2Patch is not linked to it." (event **5823**) | The console was installed after Easy2Patch, or its location has changed. | Run the script below. |
| "A file of the Configuration Manager console was not found: …" (event **5823**) | The console installation is incomplete. | Repair the console. |

Run the script in PowerShell opened as administrator (change the path if the folder is different):

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Program Files\Easy2Patch Web Edition\sccm-console.ps1"
```

The script only writes the console folder to the `ConfigMgr\Web.config` file; you can run it again. The helper restarts by itself. Easy2Patch performs this step itself at every installation and update.

The message "The WSUS administration API (UpdateServices-API) is not installed on the Easy2Patch server." is not related to SCCM: install the API with `Install-WindowsFeature UpdateServices-API`, then recycle the application pool of the helper (`ConfigMgr`).

## API address: automatic or manual?

The **API address** field on the **Settings › Connection Settings › SCCM** and **WSUS** pages is **automatic** by default: it consists of the address you opened Easy2Patch with and the `/ConfigMgr` path (for example `https://e2p.company.local/ConfigMgr`). In a standard installation the helper is in the same site as Easy2Patch, so you do not need to change this address.

If you changed the address manually, the **edited** label appears next to the field. When do you enter it manually?

* If the helper is installed on another server.
* If users access Easy2Patch through a load balancer or reverse proxy with a name that the server itself cannot reach: enter an address at which the server can reach itself.

The **Reset to automatic** icon returns the field to the default. The **Test address** icon immediately tries whether the address can be reached: "API address reachable" or "API address not reachable".

> [!NOTE]
> The automatic address is generated from the browser address you opened the page with. If you open and save the settings with an address that is valid only on the server itself (for example `127.0.0.1`), the helper is contacted with this address; we recommend that you open and save the page with the full name users use (the name in the certificate).

## Health check

Open the `https://<Easy2Patch address>/ConfigMgr/` and `https://<Easy2Patch address>/WSUS/` addresses in the browser; if the helper is running, it returns a response that says it is running. Then use **Test connection** on the channel page.

The helper starts on the first request (cold start); the first response after the application pool restarts can take from a few seconds to a minute. Easy2Patch wakes the helper itself at startup and tries the connection several times; during this time the state shows **Testing the connection**. If you see "Target connection could not be established" in the logs, check that the start mode of the helper application pool in IIS is **AlwaysRunning**, the idle time-out is **0** and the Application Initialization feature is installed.
