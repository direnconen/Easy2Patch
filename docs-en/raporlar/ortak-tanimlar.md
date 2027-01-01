# Common definitions in reports

[Türkçe](../../docs/raporlar/ortak-tanimlar.md)

The SCCM, WSUS and Intune reports share the definitions below; the same number means the same thing in different reports. A short line under the KPI boxes states which scope is calculated.

## Missing updates and compliance

| Definition | Behavior |
|---|---|
| **Superseded and expired updates** | In SCCM reports they are **not counted as missing** by default; only current (Active) updates count as missing. Superseded missing ones are shown separately in the **Superseded (cleanup)** box. In WSUS reports **Supersede state** is "Not superseded" by default; the WSUS cleanup count is shown in the box of the same name. If you want the old view, choose **All** in the related filter. |
| **State unknown** | A machine whose updates all have the state Unknown, or that has not been scanned, is **not counted as compliant**. The machine is counted separately as **State unknown**; the **Machine status** column in machine tables shows the values Compliant, Non-compliant and Unknown. |
| **Machines pending restart** | A machine that has an update in the Pending Restart state **or** whose client reports a restart flag. The same definition is used in the Executive Overview, patch compliance and the risk scorecard. |
| **WSUS: compliance on active computers** | Besides the patch compliance percentage, it is also calculated for computers that have communicated with WSUS in the last **14 days** only. Computers that have not connected for longer than this threshold are counted in the **Computers not reporting** box; this way passive devices do not lower the rate misleadingly. |
| **Default date range** | In compliance and executive reports it is **90 days** (the report default in Settings). The same question is not calculated with different ranges in different reports. |
| **WSUS cleanup candidates** | For an update to count as "not needed on any computer", both its release and its arrival in WSUS must be at least **90 days** ago. Newer ones are separated as **Not needed (new)**; do not decline these. |
| **Risk scorecard** | An active client that has no completed scan in the last 7 days is shown at the **Scan not current** level even if nothing appears to be missing (it gets an extra risk score). The restart score is counted once per machine. |

## Intune and inventory

| Definition | Behavior |
|---|---|
| **macOS in Windows reports** | In Intune reports labeled Windows, the operating system default is the Windows family; **macOS devices** are counted in a separate box. No TPM or UEFI recommendation is given to Mac devices; for disk encryption FileVault is the criterion. |
| **BIOS and agent: Current / Old** | These states are a **within the fleet** comparison (against the newest version in the fleet); they are not compared with the vendor's latest version. The labels say "within the fleet". |

## Interaction

* In a report, a filter applies to the **whole page**. Sections not affected by the filter are labeled "independent of the filter".
* Text filters and table column filters share the same match selector ([Viewing reports](rapor-goruntuleme.md#filters)).

Schedules created before an update keep running with the old scope; for details, see the [Scheduled reports](zamanlanmis-raporlar.md#existing-schedules-after-an-update) section.
