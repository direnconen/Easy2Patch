# Environment score

[Türkçe](../../docs/panel/ortam-skoru.md)

The **Environment score** summarizes the state of your patching and update environment with a single score from 0–100 and a letter grade (A–E). The score cards at the top of the dashboard show this score; clicking a card opens the **score detail** page, which explains with tables and charts why the score came out this way.

The basic rule of the score is explainability: every point is tied to a measured number, a written target and a fixed weight. For every measure you see on the screen, its value, target, unacceptable limit and how many points it cost you are shown; for SCCM and WSUS measures, and for Intune measures that have a report counterpart when Intune report data is synchronized, **Open in report** opens the report that gives the same number with the same parameters.

## What is visible by license

| License | Included in the score |
|---|---|
| **Free** | There is no score; score cards are not shown on the dashboard, and the score detail page redirects to the dashboard. |
| **Standard** | Patch compliance and vulnerability risk (WSUS-sourced measures), WSUS environment, Patch Pipeline. |
| **Advanced** | In addition to Standard, the SCCM environment. |
| **Enterprise / Demo** | In addition to Advanced, the Intune environment; Entra ID identity and conditional access measures, Defender for Endpoint measures. |

Environments not covered by your license are not calculated or shown. An environment that is licensed but whose connection is not defined appears as **Not configured** on the card and is not included in the overall score until its connection is defined.

## From the dashboard to the score detail

* **Overall score card**: large score, letter, 7-day change, small 30-day trend, three component chips (Patch compliance · Environment · Patch pipeline) and data coverage. If a cap was applied, a warning line appears on the card. Clicking the card opens the **Overview** tab of the score detail; clicking a chip opens that component's tab.
* **Environment cards**: a score, letter and three heading bars (Configuration · Performance · Security) for each licensed environment (SCCM, WSUS, Intune). Clicking the card opens that environment's tab; clicking a bar opens the measure table of that heading.
* The score detail page is not in the menu; it opens only from the dashboard. You return to the dashboard with the **Dashboard › Environment score** path at the top of the page.
* If the score has not yet been calculated in a new installation, the card shows **Calculating the score**; the first calculation may take a few minutes.

The score is calculated automatically every day at 06:30 and after inventory statistics are refreshed; this job appears on the **Settings › Schedule** page. Past snapshots are kept for 400 days.

## How the score is calculated

### Components

```
OVERALL SCORE (0–100, A–E)
├─ Patch compliance and vulnerability risk ... 45%
├─ Environment Health ........................ 45%
│     ├─ SCCM    Configuration 30% · Performance 30% · Security 40%
│     ├─ WSUS    Configuration 30% · Performance 30% · Security 40%
│     └─ Intune  Configuration 30% · Performance 30% · Security 40%
│                (Security = Identity and Conditional Access 50% + Device Security 50%)
└─ Patch Pipeline ............................ 10%
```

* **Patch compliance and vulnerability risk**: patch compliance and vulnerability risk of software on endpoints; counted once per device name across environments.
* **Environment Health**: infrastructure health of licensed environments with a defined connection. The weight of each environment is set by the share of devices it manages (each environment at least 15%, then scaled to 100% in total). The screen writes it like "SCCM 5,000 devices → 71%".
* **Patch Pipeline**: Easy2Patch's own operation: catalog freshness, publish plans, publish success, target connections.

The same thing is not counted twice: patch compliance and vulnerabilities on endpoints are counted only in the Patch compliance component, Microsoft update compliance only in the Security heading of the environment that deploys the update; environment headings measure infrastructure.

### Measure score

* **Numeric measure**: each measure has a target (T) and an unacceptable limit (U). The score is calculated linearly between the two and clipped to 0–100:

  `score = 100 × (value − U) / (T − U)`

  Example: for the active client ratio, target 98%, unacceptable 80%, value 92% → 100 × (92 − 80) / (98 − 80) = **66.7**.
* **Pass/fail measure**: pass 100, fail 0. In partial checks the fraction met is taken (for example, if the compliant device requirement is "or"-ed with MFA → 50).
* **Critical coverage measures** are scored by threshold, not by ratio. Example: for MFA for admin roles, target 100%, unacceptable 80%; if 11 of 15 roles are protected (73.3%), the score is **0**; if 14 are protected, **66.7**. Compliance policy coverage is measured with the same threshold on the number of devices (100% / 80%). An expired signing certificate gets **0** points.

### Points lost

The **Points lost** column in the measure tables is the points lost **from the score in the table heading** because of that measure: the share of the measure in the heading × (100 − score). The sum of the column is 100 − heading score; for example, if Identity and Conditional Access is 75.6, the row losses total 24.4. Opening a row also shows the **effect on the overall score** of the same measure (its share in the overall score × (100 − score)). The **Loss** column in the components table is relative to the overall score, and its sum is 100 − overall score (excluding caps).

### Severity weights

In environment headings, the weight of each measure is fixed by its severity:

| Severity | Weight |
|---|---|
| Critical | 10 |
| High | 6 |
| Medium | 3 |
| Low | 1 |

The measures of the Patch compliance and Patch Pipeline components carry fixed internal weights (the **Weight** column in the tables below).

**Heading score** = Σ(weight × score) / Σ(weight); **environment score** = 0.30 × Configuration + 0.30 × Performance + 0.40 × Security; **overall score** = 0.45 × Patch compliance + 0.45 × Environment + 0.10 × Patch Pipeline. The internal calculation is done with one decimal, and the overall score is rounded to a whole number. The **How it was calculated** row of the score detail shows this calculation with real numbers (for example, `0.45 × 72 + 0.45 × 81 + 0.10 × 90 = 77.4 → 77`).

### A measure without data is left out

A measure whose data cannot be obtained (connection not defined, permission missing, no tenant license, source error, not enough history) is counted **neither as 0 nor as 100**: it is left out, its weight is distributed proportionally among the other measures in the same heading and the **data coverage** drops.

* **Data coverage** = weight of measures with data / weight of applicable measures.
* If the coverage of a heading is **below 60%**, the heading becomes **Insufficient data** (gray), is not scored and its weight is distributed to the other headings at the level above.
* A component that cannot be read or has no data (for example, Patch compliance and vulnerability risk) is **never counted as 0 points**: "No data" is shown, it leaves a gap in the history chart, produces no "loss" and its weight is distributed to the other components. The overall score is calculated as partial (low coverage) if the coverage of the remaining components is **above 50%**; if below, it is Insufficient data. Since measure version 2, past records are rescored with the same rule: if none of the installs matched to the catalog is current while there are old versions (G1), or there are old installs while there is no current one (G2), this is counted as a half-read inventory and the measure becomes "No data". If the KEV list cannot be used, the KEV measure (G3) is not scored and no cap is applied.
* Measures that have no counterpart in your environment (for example, an iOS policy when there are no iOS devices, a risk policy when there is no P2 license) are written **Not applicable** and do not lower coverage.

The **Data coverage** section of the score detail lists every measure not included in the calculation and its reason.

### Caps

In three cases that must not be buried in the average, the score is limited; the screen shows the line "Cap: at most 59 because of …" and a separate bar in the waterfall chart:

| Case | Limit |
|---|---|
| There are devices with an installed, actively exploited vulnerability (KEV) past its CISA due date | Overall score at most **59** |
| No MFA requirement in the tenant (no enabled conditional access policy requiring MFA and security defaults are off) | Intune Security at most **40** |
| WSUS synchronization has not succeeded for more than 7 days | WSUS environment score at most **59** |

### Letter grades

| Letter | Score |
|---|---|
| **A** | 90 and above |
| **B** | 75–89 |
| **C** | 60–74 |
| **D** | 40–59 |
| **E** | Below 40 |

The colors on cards and charts are tied to these bands too.

### Change and points you can gain

* **Change**: calculated against the snapshot of 7 and 30 days ago. If the score model changes, old raw values are rescored with the new model; the trend does not break. The screen shows the model in use like "Score model 1".
* **Top 10 actions by points gained**: each measure is pulled to its target on its own and the overall score is recalculated; the difference is the points that action would gain (an exact calculation, not an estimate).
* In Microsoft update measures, only updates **older than 30 days** are counted; newly released monthly updates do not lower the score immediately.
* Weights and thresholds are fixed and cannot be changed by the user, so scores remain comparable over time and between environments.

## Measure list

T = target, U = unacceptable limit. Severity: C = Critical, H = High, M = Medium, L = Low.

### Patch compliance and vulnerability risk (45%)

| Code | Measure | T / U | Weight |
|---|---|---|---|
| G1 | Third-party patch compliance | 95% / 50% | 30 |
| G2 | Critical vulnerability exposure | 0% / 10% | 20 |
| G3 | Actively exploited vulnerability (KEV) ¹ | 0% / 5% (+ cap) | 20 |
| G4 | Vulnerability closing speed (critical ≤ 14, high ≤ 30 days) | 90% / 40% | 15 |
| G5 | Out-of-support operating system (those receiving extended security updates are separated) | 0% / 10% | 15 |

¹ G3 is calculated only while the CISA KEV list is current (last successful download no older than 7 days). If there is no list, G3 counts as "no data": it neither adds to nor subtracts from the score, no cap is applied and the measure is not shown in the score detail.

### SCCM

| Code | Measure | T / U | Severity |
|---|---|---|---|
| **Configuration** | | | |
| S-Y1 | Maintenance window on servers | 100% / 70% | M |
| S-Y2 | Boundary group layout | partial | M |
| S-Y3 | Superseded updates remaining in deployment (Microsoft updates only; numerator and denominator same scope, old third-party copies are in S-Y4) | 0% / 20% | H |
| S-Y4 | Old third-party copies in deployment | 0 / 20 | M |
| S-Y5 | Client version consistency | 95% / 70% | L |
| **Performance** | | | |
| S-P1 | Active clients | 98% / 80% | C |
| S-P2 | Healthy clients | 95% / 75% | H |
| S-P3 | Scan in the last 7 days | 95% / 75% | C |
| S-P4 | Scan success | 95% / 80% | H |
| S-P5 | Policy retrieval (7 days) | 98% / 85% | M |
| S-P6 | Content distribution | 99% / 90% | H |
| S-P7 | Machines with installation errors | 1% / 10% | H |
| S-P8 | Pending restart | 5% / 25% | M |
| S-P9 | Application deployment success | 98% / 85% | H |
| S-P10 | Site database fill level | 85% / 97% | L |
| **Security** | | | |
| S-G1 | Machines at high patching risk | 2% / 20% | C |
| S-G2 | Microsoft update compliance | 95% / 75% | C |
| S-G3 | Number of full administrators | ≤ 3 / ≥ 10 | H |
| S-G4 | Administrator assignments by group | 80% / 20% | M |

### WSUS

| Code | Measure | T / U | Severity |
|---|---|---|---|
| **Configuration** | | | |
| W-Y1 | Superseded updates not declined | 5% / 40% | H |
| W-Y2 | Share of cleanup candidates | 10% / 50% | M |
| W-Y3 | Stale computer records (30 days) | 2% / 15% | M |
| W-Y4 | Unnecessary content | 5% / 30% | L |
| **Performance** | | | |
| W-P1 | Synchronization success (30 days) | 100% / 80% | C |
| W-P2 | Last successful synchronization | ≤ 1 day / ≥ 7 days (+ cap) | C |
| W-P3 | Contact in the last 7 days | 95% / 75% | H |
| W-P4 | Never reported | 0% / 10% | M |
| W-P5 | Computers with installation errors (30 days) | 1% / 10% | H |
| W-P6 | Update database fill level | 85% / 97% | M |
| **Security** | | | |
| W-G1 | Computers missing critical updates | 2% / 25% | C |
| W-G2 | Microsoft update compliance | 98% / 85% | C |
| W-G3 | Secure WSUS connection | pass/fail | H |
| W-G4 | Third-party signing certificate: the certificate that actually signs the scripts (the separate SCCM certificate if on and selected, otherwise the WSUS signing certificate); validity > 30 days, key ≥ 2048 bit, SHA-256; 0 if expired | partial | C/M |

### Intune

| Code | Measure | T / U | Severity |
|---|---|---|---|
| **Configuration** | | | |
| I-Y1 | Share of devices covered by a compliance policy | 100% / 80% | C |
| I-Y2 | Devices without a policy counted as noncompliant | pass/fail | H |
| I-Y3 | Compliance validity period | ≤ 30 days | M |
| I-Y4 | Grace period before blocking on noncompliance | ≤ 72 hours | M |
| I-Y5 | Update ring coverage | 100% / 90% | C |
| I-Y6 | Ring deadlines | deferral ≤ 7, deadline ≤ 7, grace ≤ 3 days | M |
| I-Y7 | No paused ring | pass/fail | H |
| I-Y8 | Supported feature update target | end of support > 180 days | M |
| I-Y9 | Apple certificate and enrollment program expiry | none expired / none with less than 30 days left | C/H |
| I-Y10 | Connector health | active + last connection ≤ 24 hours | H |
| I-Y11 | Share of unassigned policies | 5% / 20% | L |
| I-Y12 | Intune role layout | ≤ 2 broad roles or unscoped assignment | L |
| **Performance** | | | |
| I-P1 | Synchronization freshness (7 days) | 95% / 80% | C |
| I-P2 | Stale records | 2% / 10% | M |
| I-P3 | Profile deployment success | 98% / 90% | H |
| I-P4 | Profile conflicts | 0% / 2% | M |
| I-P5 | Intune app installation success | 98% / 85% | H |
| I-P6 | Windows update installation errors | 2% / 10% | H |
| I-P7 | Low disk space | 5% / 15% | M |
| I-P8 | User experience score (relative to baseline) | ≥ 0 / ≤ −10 | M |
| I-P9 | Boot time (median) | 45 s / 90 s | L |
| I-P10 | Blue screens (30 days) | 2% / 5% | M |
| I-P11 | Application reliability | 5% / 15% | L |
| **Security — Identity and Conditional Access (50%)** | | | |
| I-K1 | Basic identity protection (+ cap) | pass/fail | C |
| I-K2 | MFA for admin roles | 100% / 80% | C |
| I-K3 | MFA for all users | pass/fail | H |
| I-K4 | Legacy authentication blocked | pass/fail | C |
| I-K5 | Phishing-resistant MFA for administrators | pass/fail | H |
| I-K6 | Risky sign-in policy (P2) | pass/fail | H |
| I-K7 | Risky user policy (P2) | pass/fail | H |
| I-K8 | Compliant device requirement | partial | H |
| I-K9 | Security info registration protected | pass/fail | M |
| I-K10 | Device code flow blocked | pass/fail | M |
| I-K11 | MFA for admin portals | pass/fail | M |
| I-K12 | Policies pending in report-only (older than 30 days) | count | L |
| I-K13 | Emergency access account setup (≥ 2 accounts) | pass/fail | M |
| I-K14 | Trusted location setup | pass/fail | M |
| I-K15 | User MFA coverage | 95% / 80% | H |
| I-K16 | No administrator without MFA | 0 | C |
| I-K17 | Number of Global Administrators | 2–4 | H |
| I-K18 | Privileged role spread | < 10 | M |
| I-K19 | Just-in-time privilege | ratio | M |
| I-K20 | Risky privileged account | 0 | H |
| I-K21 | Weak authentication methods | pass/fail | M |
| I-K22 | Stale identity devices (90 days) | 5% / 20% | L |
| **Security — Device Security (50%)** | | | |
| I-C1 | Compliance rate | 95% / 85% | C |
| I-C2 | Windows patch compliance | 90% / 70% | C |
| I-C3 | No device behind an exploited vulnerability | pass/fail | C |
| I-C4 | Disk encryption | 98% / 90% | H |
| I-C5 | Recovery key backed up | 100% / 95% | M |
| I-C6 | Antivirus health | 98% / 90% | H |
| I-C7 | Tamper protection | 95% / 80% | M |
| I-C8 | No active malware | pass/fail | C |
| I-C9 | Firewall | 98% / 90% | H |
| I-C10 | Device security policy families | partial | H |
| I-C11 | Local administrator password management | pass/fail | H |
| I-C12 | Defender protection connection | pass/fail | H |
| I-C13 | Defender protection onboarding | 98% / 80% | H |
| I-C14 | High-risk devices | 0% / 5% | M |
| I-C15 | No jailbreak / root | pass/fail | C |
| I-C16 | Partner threat state | pass/fail | C |
| I-C17 | Boot integrity | 95% / 85% | M |
| I-C18 | Windows Hello for Business | pass/fail | M |
| I-C19 | App protection | partial | H |

Microsoft Secure Score, Defender exposure score and similar values are shown in a separate box with the **Info** label in the score detail; so that the same checks are not counted twice, they are not included in the score.

#### Which report the Intune measures are read from

If Intune report data synchronization is on and the last synchronization is fresh (3 times the synchronization interval, at least 24 hours; 7 days for manual-only synchronization), the measures below are read from the Intune report's own summary numbers. The number on the score screen is the same as the number you see in the report, and **Open in report** opens the report with the same parameters. If synchronization is off, has not yet been done or the last synchronization is old, the same measures are read directly from Microsoft Graph as before; in that case the row has no report link and the small **i** icon shows the reason (connection missing, synchronization off, not yet synchronized or the score was calculated before synchronization).

| Measure | Report · summary | Value |
|---|---|---|
| I-C1 Compliance rate | Intune › Device compliance | Compliance % |
| I-C4 Disk encryption | Intune › Disk encryption (BitLocker) | Encrypted % |
| I-C6 Antivirus protection | Intune › Microsoft Defender Antivirus status | (devices − no protection data − protection off) / (devices − no protection data) |
| I-C7 Tamper protection | Intune › Microsoft Defender Antivirus status | (devices − no protection data − tamper protection off) / (devices − no protection data) |
| I-C8 Active malware | Intune › Malware detections | Number of devices with an active threat (0 = passed) |
| I-C9 Firewall | Intune › Microsoft Defender Antivirus status | (devices − firewall unhealthy) / devices |
| I-C10 Endpoint security families | Intune › Endpoint Security Policies | % of devices with all basic protections |
| I-C17 Boot integrity | Intune › Device Security Features (TPM, VBS, Credential Guard) | Secure Boot compliant / (compliant + missing); if the report has no Secure Boot evaluation, Graph health attestation |
| I-P1 Synchronization freshness | Intune › Not syncing / stale devices (last sync < today − 7 days) | Syncing / devices |
| I-P2 Stale devices | Intune › Not syncing / stale devices (last sync < today − 30 days) | Not syncing % |
| I-P3 Profile success | Intune › Configuration Profiles Status | Success % |
| I-P4 Profile conflicts | Intune › Configuration Profiles Status | Conflicting status / status |
| I-P5 Easy2Patch app installation | Intune › App installation status (Published by = Easy2Patch) | Success % |
| I-P7 Low disk | Intune › Hardware inventory | Critical free space / devices |
| I-Y5 Update ring coverage | Intune › Windows Update Status (summary + rings) | Devices in assigned rings / Windows devices |
| I-Y6 Ring deadlines | Intune › Windows Update Status (rings) | In assigned rings, deferral ≤ 7, deadline ≤ 7, grace ≤ 3 days |
| I-Y7 Paused ring | Intune › Windows Update Status (rings) | No paused among assigned rings |
| I-Y8 Feature update support | Intune › Windows Update Status (profiles) | Fewest remaining support days among assigned feature update profiles |
| I-Y11 Unassigned policies | Intune › Policy and App Assignments | Unassigned policies / policies |

The Identity and Conditional Access measures (I-K…), Defender for Endpoint measures (I-C13, I-C14), I-Y12 (Intune roles) and other Intune measures without a report counterpart are always read from Microsoft Graph.

With this change the score model became version 3. Weights, targets and caps did not change; scores calculated earlier are rescored with the new model from their own stored raw measurements, so the historical trend stays continuous and comparable. Because the Intune measures of past scores were read from Graph that day, no report link appears for them.

### Patch Pipeline (10%)

| Code | Measure | T / U | Weight |
|---|---|---|---|
| H1 | Catalog freshness | ≤ 1 day / ≥ 7 days | 20 |
| H2 | Scheduled publish plans (active and last run succeeded) | partial per channel | 20 |
| H3 | Publish success (30 days) | 98% / 80% | 20 |
| H4 | Products in scope that are still outdated | 0% / 30% | 15 |
| H5 | Target connections | 100% / 50% | 15 |
| H6 | Scheduler heartbeat | ≤ 2 min / ≥ 15 min | 10 |

## Intune permissions

Intune, Entra ID and Defender measures are read with the **read-only application permissions** granted to the app registration used in the Intune connection. The **Permission status** table on the **Settings › Connection Settings › Intune** page shows whether each permission is required, whether it is granted and which measures it unlocks; the **Check again** button rechecks permissions at once ([Intune](../ayarlar/baglanti-ayarlari/intune.md)).

| Permission | Service | Requirement | Measures unlocked |
|---|---|---|---|
| DeviceManagementManagedDevices.Read.All | Microsoft Graph | Required | I-P1, I-P2, I-P7–I-P11, I-C1, I-C4, I-C15, I-C16 |
| DeviceManagementConfiguration.Read.All | Microsoft Graph | Required | I-Y1–I-Y8, I-Y11, I-P3, I-P4, I-P6, I-C2, I-C3, I-C10, I-C11 |
| DeviceManagementServiceConfig.Read.All | Microsoft Graph | Required | I-Y9, I-Y10, I-C12, I-C18 |
| DeviceManagementApps.Read.All | Microsoft Graph | Required | I-Y9, I-C19 |
| DeviceManagementApps.ReadWrite.All | Microsoft Graph | Required (already granted for Intune publishing) | Intune report exports: I-Y1, I-P3, I-P4, I-P6, I-C6–I-C9, I-C17 |
| DeviceManagementRBAC.Read.All | Microsoft Graph | Optional | I-Y12 |
| Policy.Read.All | Microsoft Graph | Required | I-K1–I-K14, I-K21 |
| RoleManagement.Read.Directory | Microsoft Graph | Required | I-K16–I-K20 |
| AuditLog.Read.All | Microsoft Graph | Optional · **sensitive** | I-K15, I-K16, I-K17 |
| Device.Read.All | Microsoft Graph | Optional | I-K22 |
| BitlockerKey.ReadBasic.All | Microsoft Graph | Optional | I-C5 (the key itself is not read) |
| LicenseAssignment.Read.All | Microsoft Graph | Required | Tenant licences (which measures are applicable) |
| SecurityEvents.Read.All | Microsoft Graph | Optional | Secure Score (information only) |
| Machine.Read.All | WindowsDefenderATP | Optional (Defender capability) | I-C13, I-C14 |
| Score.Read.All | WindowsDefenderATP | Optional (Defender capability) | Defender scores (information only) |

* If a broader equivalent of a permission is granted (for example, `.ReadWrite.All` instead of `.Read.All`, or `Directory.Read.All`), the permission counts as satisfied; the table shows which permission satisfies it.
* **AuditLog.Read.All is sensitive**: besides MFA registration status, it also gives the right to read sign-in logs. If you do not grant it, only I-K15, I-K16 and I-K17 are left out.
* A missing permission does not lower the score: the related measures are left out with the reason "Permission missing" and data coverage drops. If one of the required permissions is missing, a large part of the Intune environment score may be **Insufficient data**.
* The **Tenant licences** row shows whether Entra ID P1/P2, Intune and Defender for Endpoint licenses exist in the tenant. Measures that require P1/P2 count as **Not applicable** without a license.

### How to grant permissions

1. In the Entra admin center, open **App registrations** › the application you use in the Intune connection › **API permissions** › **Add a permission**.
2. Add the permissions above under **Microsoft Graph** › **Application permissions**. The Defender permissions are on the **APIs my organization uses** tab under the name **WindowsDefenderATP**.
3. Click the **Grant admin consent** button.
4. In Easy2Patch, click **Check again** on the **Settings › Connection Settings › Intune** page. The new permissions are used in the next score calculation.

## If Insufficient data appears: data prerequisites

If a heading (for example, SCCM **Performance**) or a component chip on the dashboard shows **Insufficient data** / **—**, hover over it: at most three measures that lower coverage the most are listed with their status and the source's short reason. Clicking the row opens the measure list of that heading.

If the source has no data, **waiting does not change the result**. Only the vulnerability closing speed (G4) needs at least 30 days of risk history. The **Data readiness** card on the **Overview** tab of the score detail shows, in a single table, the status (complete / partial / missing) of each prerequisite below, the last run of the jobs and the source's short reason.

| Screen area | Required setting / permission | Data that must be collected | Producer of the data |
|---|---|---|---|
| Overall score | License + at least 50% coverage of components | Patch compliance (45%), Environment (45%), Patch pipeline (10%) | **score.compute** job |
| Patch compliance — G1 (third-party patch compliance) | SCCM or Intune license. **Add/Remove Programs** hardware inventory class on in SCCM client settings | Per-device installed software inventory | **inventory.snapshot** job (every 3 hours) |
| Patch compliance — G2 / G4 (critical vulnerability, closing speed) | Same | Daily risk snapshot; **at least 30 days for G4** | **inventory.statistic** job |
| Patch compliance — G3 (KEV) | Live catalog | CISA KEV list + per-device inventory | **kev.sync** + inventory.snapshot |
| Patch compliance — G5 (out-of-support operating system) | SCCM / WSUS report connection or Intune | Operating system distribution | Reports |
| SCCM Configuration | SCCM report database connection (read-only on CM_xxx, `db_datareader`) | Boundary groups, maintenance windows, client versions | SCCM reports |
| SCCM Performance | Same connection + **client health / client activity** data in SCCM + **software update point scan** | `v_CH_ClientSummary`, `v_UpdateScanStatus`, distribution point content state, database size, completed Easy2Patch application deployments | SCCM reports + inventory.statistic |
| SCCM Security | Same connection | Compliance state of Microsoft updates **older than 30 days**, risk tier, SCCM administrator roles | SCCM reports |
| WSUS Configuration / Performance | WSUS (SUSDB) report connection | Synchronization history, cleanup candidates, client notifications, content store | WSUS reports |
| WSUS Security | SUSDB connection + **WSUS connection defined** (SSL measure) + **signing certificate selected or known** | Client compliance reporting for updates older than 30 days | WSUS reports + connection setting |
| Third-party patch compliance card | Same as G1 | Per-device installed software inventory | inventory.snapshot |

When the inventory is empty, the **Third-party patch compliance** card also shows the reason: the job is off, it never ran, the last run failed (with the error message) or it ran but wrote no rows. The job status is on the **Logs › Jobs** tab (inventory.snapshot = "Inventory snapshot", inventory.statistic = "Product statistics (installed/required)"). Details: [Requirements and permissions](../kurulum/gereksinimler-ve-izinler.md).

## Why is my score low, and how do I raise it?

1. **Look at the cap.** If there is a "Cap" line on the **Overview** tab of the score detail, fix that first: past-due KEV vulnerabilities, the MFA requirement or WSUS synchronization. Until the cap is lifted, other improvements cannot take the overall score above 59.
2. **Follow the top 10 actions by points gained.** The list shows, with an exact calculation, how many points pulling each measure to target would add to the overall score; the link in each row opens the related screen or report.
3. **Look at the waterfall chart.** It shows in which component the most points are lost; on the related tab, sort by the **Points lost** column.
4. **Raise data coverage.** If coverage is low, the score is based on fewer measures. Define the missing connections and grant the Intune permissions according to the reasons in the **Data coverage** section.
5. **Common causes and solutions:**

| Symptom | What to do |
|---|---|
| G1 / H4 low: outdated third-party products | Bring the outdated products into publish scope and turn on the scheduled publish plan. |
| G2 / G3 low: critical or exploited vulnerabilities | Find the products with the critical and KEV filters in the **CVE** list and publish them first. |
| G5 low: out-of-support operating system | Upgrade the devices listed in the report or enroll them in extended security updates. |
| SCCM / WSUS Performance low | Repair passive and non-scanning clients; run synchronization and cleanup regularly in WSUS. |
| Microsoft update compliance low | Deploy the missing updates older than 30 days; finish the machines pending restart. |
| Intune Identity and Conditional Access low | Set the conditional access policies that require MFA for administrators and all users to **on** (report-only mode earns no points) and block legacy authentication. |
| Intune Device Security low | Assign compliance, disk encryption, antivirus and firewall policies to all platforms. |
| Patch Pipeline low | Check that the catalog is current, that scheduled publish plans are active and that target connections are healthy. |

The effect of changes appears in the next score calculation. To see it at once, if you have permission you can recalculate it in the score detail (at most once every 10 minutes).
