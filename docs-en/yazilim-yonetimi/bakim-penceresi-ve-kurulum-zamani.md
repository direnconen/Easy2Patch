# Maintenance window and installation time

[Türkçe](../../docs/yazilim-yonetimi/bakim-penceresi-ve-kurulum-zamani.md)

This page describes the windows that decide **when** an application or an update is installed on a device: the SCCM **maintenance window** and the Easy2Patch **ring opening** and **installation** windows. These windows do different jobs and work together.

> [!NOTE]
> The **Maintenance** button on the channel page is not a time window; it is for cleaning up Easy2Patch objects in the target system: [Objects on the target (Maintenance)](hedefteki-nesneler.md).

## In short

| Window | Owner | What it decides | Where it is set |
|---|---|---|---|
| **SCCM maintenance window** | SCCM | **During which hours** the device can perform a required installation and restart. A window of type **All deployments** applies to all applications sent to the collection. | SCCM console › properties of the collection › **Maintenance Windows** |
| **Ring opening window** | Easy2Patch | **During which hours** Easy2Patch can start the next ring (create the deployment). | Ring set |
| **Installation window** | Easy2Patch | **At which hour the deadline** of a required installation in a ring is placed. Only for that ring or product. | Ring; product-specific setting |

The default of the Easy2Patch windows is **Always**. You do not need to touch them unless you need to; in that case only the SCCM maintenance window decides the installation time.

## Why does Easy2Patch have its own windows?

An SCCM maintenance window is defined for a **device collection**. A window of type **All deployments** applies the same hours to all applications, updates and task sequences sent to that collection. So in SCCM you cannot say these two things:

* "Install **only this software** during the lunch break" (the window affects everything in the collection).
* "Do not start a **new ring** on the weekend or a holiday" (SCCM has no concept of rings).

In Intune, there is no maintenance window for applications at all.

Easy2Patch has two separate windows for these two needs:

* **Ring opening window:** when Easy2Patch can start a new ring (when it creates the deployment).
* **Installation window:** at which hour the deadline of a required installation is placed.

These windows **do not touch** your maintenance windows in SCCM; the three work together. The Easy2Patch windows:

* **Affect only that product.** Your Windows updates and task sequences do not change.
* **Work the same way in SCCM and in Intune.**
* Know **holidays and closing days** (excluded dates).
* Do not require you to ask the SCCM administrator to change the collection's maintenance window.

**Analogy:** The SCCM maintenance window is the opening hours of a building. The Easy2Patch installation window is the appointment you made inside the building for this job. The appointment must fall while the building is open; Easy2Patch checks this in the ring set preview.

> [!NOTE]
> If a device is in more than one collection, SCCM combines the windows of those collections: overlapping windows become one window, non-overlapping ones separate windows. A device's window comes from all collections it is a member of.

## What should I use in which case?

| What you want | Use |
|---|---|
| Nothing is installed on servers during working hours, servers do not restart during working hours | SCCM maintenance window (in SCCM, on the collection) |
| The required installation of only this application happens during the lunch break or at night | Easy2Patch **installation window** |
| A new ring does not start on Friday evening, the weekend or a holiday | Easy2Patch **ring opening window** and excluded dates |
| Setting the installation time in Intune | Easy2Patch **installation window** (there is no other way in Intune) |
| An urgent patch is installed right away on a collection that has a maintenance window | **Install outside maintenance windows** in the ring's **Deployment settings** (if needed, **Restart outside maintenance windows**) |
| I have no special requirement | Do not touch anything; the Easy2Patch windows stay **Always** |

## Who is affected and when?

When a product is published and deployed to SCCM, the steps are:

| Step | Who does it | Waits for the maintenance window? |
|---|---|---|
| Creating the application, sending the content to distribution points | Easy2Patch and the SCCM server | No |
| Creating the deployment | Easy2Patch | No. For a ring-managed product, only while the **ring opening window** is open. |
| The device learns about the deployment | SCCM client (policy polling; once an hour by default) | No |
| Downloading the installation files to the device | SCCM client | No; it also downloads outside the window |
| **Required installation** (when the deadline arrives) | SCCM client | **Yes**; it waits until the window opens |
| **Available installation** (the user starts it from Software Center) | User | No; it starts right away |
| Restart | SCCM client | **Yes**; unless **Restart outside maintenance windows** is on, it waits for the window |
| The result reaches Easy2Patch | SCCM → Easy2Patch | No. A device waiting for a window appears as **In progress › Waiting for a maintenance window**. |

In short, the work Easy2Patch does on the server is independent of the maintenance window; the maintenance window decides only the time of installation and restart **on the device**.

Even if the user has defined their own working hours in Software Center, the installation happens when the deadline of a required installation arrives (maintenance window rules still apply).

## What does Easy2Patch do with the SCCM maintenance window?

* **Reads, does not write.** It does not create, change or delete maintenance windows.
* The **Checks** panel of the ring set shows a note for each SCCM collection (below).
* It writes two settings to the SCCM deployment: **Install outside maintenance windows** and **Restart outside maintenance windows**.
  * For a ring-managed product, the values come from the ring's **Deployment settings**; by default both are off.
  * For a send without rings (scheduled plan, **Publish now**, CVE-based automatic publishing), both are **off**; the deployment respects the collection's maintenance window.
* The [Deployment status](dagitim-durumu.md) page shows devices waiting for a window as **In progress › Waiting for a maintenance window**.
* The **Maintenance windows** report ([Report catalog](../raporlar/rapor-katalogu.md), Operations group) shows the windows of collections and which devices are covered by a window. The [environment score](../panel/ortam-skoru.md) measures window coverage on servers.

### Notes in the Checks panel

| Note | Meaning and what to do |
|---|---|
| No maintenance window | No window is defined on this collection. |
| Only software update and task sequence windows exist | Windows of these types do not restrict application installation. |
| N maintenance windows, X hours a week | Summary of the windows: whether one is open now and when the next opening is. |
| The minimum wait does not cover the window | The **minimum wait** of the ring is shorter than the longest closed period between two windows. The ring can be evaluated before devices had a chance to install; increase the wait. |
| Some openings of the installation window are outside the maintenance window | When the deadline falls in those hours, installation happens when the maintenance window opens. |
| The installation window never overlaps the maintenance window | Installation does not happen at the deadline; it happens in the device's next maintenance window. Make the two windows overlap or turn on **Install outside maintenance windows**. |
| "Install outside maintenance windows" is on | The maintenance window does not restrict installation in this ring. |

**Limits of the notes:**

* Only windows **defined** on the ring's target collection are read. SCCM combines the windows of **all** collections the device is a member of. If devices get a window from another collection (for example a "Servers – maintenance window" collection), the note does not show it. For coverage per device, use the **Maintenance windows** report.
* Windows defined in the device's local time are evaluated with the time zone of the Easy2Patch server.
* The window length is not compared with the application's **maximum run time** ([Why does the installation not start?](#why-does-the-installation-not-start)).

## How do the Easy2Patch windows work?

* Windows are managed with the **Windows** button on the **Ring sets** tab: several time ranges for each day, excluded dates, time basis and weekly preview. Details: [Ring publishing › Windows](../ayarlar/dagitim-ayarlari/halkali-yayin.md#windows).
* Outside the **ring opening window**, Easy2Patch does not open a new ring; it opens it in the next turn after the window opens.
* The **installation window** is used only for the **Required** purpose. The deadline is calculated as "ring opening + offset"; if this moment is outside the window, it is postponed to the first opening of the window, never moved earlier. If the window never opens, the deadline stays "ring opening + offset" without postponement.
* The installation window **places the deadline, it does not lock the installation to a time.** A device that is off at the deadline starts the installation when it turns on and receives the deployment policy. The only thing that strictly ties installation to certain hours is the SCCM maintenance window.

## Why does the installation not start?

If a device shows **In progress › Waiting for a maintenance window** for a long time in the deployment status:

1. **Look at all windows of the device.** The window may come from a collection outside the ring's target. Check the **Maintenance windows** report or the device's collections in SCCM.
2. **Is the window longer than the application's maximum run time?** SCCM starts an installation only if the **maximum run time** (Maximum allowed run time) of the deployment type fits in the time left in the window. For example, a 60-minute window never starts an installation whose maximum run time is 120 minutes. Extend the window or shorten the product's maximum run time: in the product's custom settings, **Installation › SCCM › Maximum run time (min)** ([Custom settings](ozel-ayarlar.md#installation-tab)). The time must remain enough for the installation to actually finish; an installation that exceeds it counts as failed. You can see the time written to the deployment type in the SCCM console on the **User Experience** tab of the deployment type.
3. **It may be waiting for a restart.** While **Restart outside maintenance windows** is off, a required restart waits for the window.
4. **In an emergency**, turn on **Install outside maintenance windows** in the ring's deployment setting.

SCCM sometimes reports a window problem with an error code (for example **0x87D00667**: there is no suitable maintenance window now or in the future for the installation). Devices that fall into the error state appear as **Failed** in the deployment status and count toward the ring's error rate; those still waiting for a window stay under **In progress**. The solution is the steps above.

## Intune and WSUS

* **Intune:** there is no maintenance window for applications. The installation time is decided by the Easy2Patch installation window (deadline) and the ring's restart settings.
* **WSUS:** when the update is installed on the device is decided by the client's Windows Update policy (Group Policy: automatic update schedule, active hours); Easy2Patch does not change this. If the SCCM software update point synchronizes the updates that Easy2Patch publishes to WSUS and you deploy them from SCCM, that deployment is outside Easy2Patch and SCCM maintenance window rules apply (if the device has a window of type **Software updates**, updates are installed in that window).

## Related pages

* [Ring deployment](halkalar.md)
* [Ring publishing settings](../ayarlar/dagitim-ayarlari/halkali-yayin.md)
* [Application deployment (SCCM)](../ayarlar/dagitim-ayarlari/uygulama.md)
* [Deployment status](dagitim-durumu.md)

For support, write to support@easy2patch.com; you can find the documentation at docs.easy2patch.com.
