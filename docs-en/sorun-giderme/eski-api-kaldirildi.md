# Legacy (v1) API endpoints removed

[Türkçe](../../docs/sorun-giderme/eski-api-kaldirildi.md)

The old (v1) programming interface of Easy2Patch is closed. This page describes what to do when a script, an integration or a handwritten request is answered with `410 Gone` and the `endpoint_removed` code. The Easy2Patch interface (web application) uses only the new interface (`/api/v2/…`); nobody who uses the interface is affected by this change.

## Symptom

* A script or tool sends a request to an old address on the root path (for example an address such as `/Settings/…`, `/About/…`, `/Update/…`, `/Intune/…`, `/Application/…`, that does not start with `/api/v2`) and receives **HTTP 410**.
* The response body looks like this:

  ```json
  {
    "type": "https://easy2patch/errors/endpoint_removed",
    "title": "endpoint_removed",
    "status": 410,
    "detail": "This legacy (v1) API endpoint has been removed; use GET /api/v2/about instead.",
    "code": "endpoint_removed",
    "replacement": "GET /api/v2/about"
  }
  ```

  `detail` comes in the language of the request (the `Accept-Language` header or `?lang=tr|en|de`). `replacement` gives the method and path of the equivalent in the new interface; for an endpoint without an equivalent (no longer functional) it is `null`.
* Event **4423** (Warning, "Removed legacy API endpoint called") appears in the event log and SIEM. For each closed endpoint, the event is written **once** (on the first call) while the application runs; it contains the caller's IP address and, if signed in, the user name ([Event catalog](../kayitlar/olay-katalogu.md)).
* The old document address `/api/v1/openapi.json` no longer exists (HTTP 404). The interface contract is at `/api/v2/openapi.json`; the Swagger page (if any) shows it as well.

## Cause

The old endpoints bypassed the license check and the audit record (**Logs › Activity**). For this reason, every action is closed on the server. The closing is done by the old API controllers, not by the address prefix: the interface's own pages (such as `/settings/…`, `/about`) and static files are not affected.

The old `/Login/*` addresses were closed earlier and answer with their own message (`legacy_login_removed`).

## Solution

1. Look at the `replacement` field in the response and move the call to the new address. The new interface uses the ProblemDetails error body, paged lists (`Items`, `Total`, `Page`, `PageSize`) and permission-based authorization; the request and response bodies are not the same as the old ones. For details, see the `/api/v2/openapi.json` document.
2. For sign-in, use `POST /api/v2/auth/login` and the related `/api/v2/auth/*` endpoints.
3. If `replacement` is empty (`null`), the function no longer exists: it is either done automatically (seed data, scheduled tasks) or is part of another screen in the new interface.

## Emergency fallback: temporarily opening the old endpoints

If there is a tool that still depends on the old endpoints and is waiting to be moved, the gate can be opened temporarily. Add this to the `appsettings.json` file in the site folder:

```json
"LegacyApi": { "Enabled": true }
```

* The default is **`false`** (it is also closed if the key is missing). When it is `true`, the old endpoints work as before; they require a session, but the license check and audit record of the new interface do not apply to them.
* The setting is read on every request; you do not need to restart the application after saving the file.
* This is only a temporary measure; move the tool to the new endpoint and set the key back to `false` (or delete the line).

> [!WARNING]
> Leaving the old endpoints open leaves a path outside the license and audit rules. Keep the key on only until the migration is complete.

## See also

* [Event catalog](../kayitlar/olay-katalogu.md): 4423
* [Upgrading from 4.0 and 4.x versions](../kurulum/yukseltme.md)
