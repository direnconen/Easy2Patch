# Integrity verification and signed export

[Türkçe](../../docs/kayitlar/butunluk-dogrulama.md)

So that you can prove audit records have not been changed or deleted afterwards, Easy2Patch keeps the records as a **hash chain** and **seals** the chain regularly.

## How does it work?

* **Chain:** Each audit record carries the hash of the record before it. If a record is changed or deleted, the chain of all later records breaks.
* **Seal:** By default, the Easy2Patch service seals the current state of the chain once an hour. Each seal is signed with the audit signing key of the Easy2Patch server and backed by a signed time stamp from a trusted time-stamp server (RFC 3161). If the time-stamp server cannot be reached at that moment, the seal is still created and the time stamp is added later by retrying. You select the time-stamp server on the **Settings › Management › Certificate** page ([Certificate](../ayarlar/yonetim/sertifika.md)).
* **Append-only:** Records cannot be deleted or changed from the interface or the application. The audit tables in the Easy2Patch database are also protected at database level: records and seals cannot be deleted, the tables cannot be truncated, and sealed records cannot be changed. Even if a database administrator turns this protection off, any change is revealed by the hash chain, the signed seals and the time stamps.

## Integrity strip

The strip at the top of the **Logs** page shows:

| Item | Meaning |
|---|---|
| **Integrity: verified** | No changed or deleted record was found in the chain. Other states: **not verified**, **checking**, **unavailable**. |
| **N records** and time range | The number of records in the chain and the time of the first and last record. |
| **last seal** | When the chain was last sealed; if there is no seal, "no seal yet". |
| **RFC 3161** | The time-stamp server the seals are obtained from. |

## Verifying the chain

The **Verify chain** button checks the whole chain from start to end:

* "Chain verified: N records, no gaps" — the records are intact.
* "Chain is broken: N records checked, first bad record #…" — the chain is broken from the given record on. In this case, review the accounts that have direct access to the database and contact the support team.

With the ready-made alert rules "Audit chain broken" and "Audit seal overdue" you are notified of these situations automatically ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)). If sealing fails, a notification also appears in the notification bell.

## Signed export

The **Signed export** button (Administrator only) downloads the audit records as an archive that can be verified independently. If **From** / **To** dates are selected on the **Activity** tab, only that range is exported.

The archive (zip) contains:

| File | Content |
|---|---|
| `events.jsonl` | The audit records in the selected range. |
| `seals.json` | The related seals and time stamps. |
| `keys.json` | The public keys and certificates needed to verify the seals and the archive. |
| `manifest.json` and `manifest.sig` | The contents and signature of the archive. |
| `README.txt` | An explanation of how to verify the archive. |

The archive can be verified offline; you can give it to auditors or compliance teams as evidence. For long-term retention, we recommend that you export archives regularly and keep them in your organization's immutable storage.
