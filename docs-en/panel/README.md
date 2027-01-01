# Dashboard

[Türkçe](../../docs/panel/README.md)

The **Dashboard** is the summary page that opens when you sign in to Easy2Patch. Four cards show the patch compliance, security posture, inventory and how fast vulnerabilities are closed for the third-party software in your environment.

![Dashboard](../../docs/.gitbook/assets/panel.png)

| Card | Question it answers | Page |
|---|---|---|
| **Third-party patch compliance** | How much of the third-party installs in the inventory is on the latest catalog version? | [Third-party patch compliance](ucuncu-parti-guncellik.md) |
| **Security posture** | How many critical and known-exploited vulnerabilities are linked to catalog products? | [Security posture](guvenlik-durumu.md) |
| **Inventory** | How many devices report update scans, and how many do not? | [Inventory](envanter-durumu.md) |
| **Remediation** | Are outdated installs with a known vulnerability decreasing; is there pending work? | [Remediation](acik-kapatma.md) |

The **Environment score** cards above these cards summarize your environment with a score from 0–100 and a letter grade A–E (not shown with a Free license); for details, see [Environment score](ortam-skoru.md).

## General rules

* The **?** icon next to every number on the cards explains how the number is calculated.
* Numbers are calculated from inventory and catalog data. Inventory and product statistics are refreshed by the Easy2Patch service **every three hours** by default; so the effect of a new publish appears on the dashboard within a few hours.
* The data you see on the cards is limited by your license: data from sources your license does not cover (for example, Intune with an Advanced license) is not shown.
* If a card's data cannot be loaded, the card shows "The data could not be loaded" and a **Try again** button; if there is no data to show, "Nothing to show" is written. In a new installation, it is normal for cards to look empty until the inventory is collected for the first time.
* Links on the cards (for example, **Open CVE list**, **Open software management**, **Open inventory reports**) are shown only for pages your role can access.
