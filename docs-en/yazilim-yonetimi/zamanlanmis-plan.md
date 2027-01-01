# Scheduled plan

[Türkçe](../../docs/yazilim-yonetimi/zamanlanmis-plan.md)

Each channel has its own **scheduled publish plan**. The products you add to the plan are published automatically by the Easy2Patch service every time the plan runs; if the catalog has a new version of a product, that version is sent to the target. The plan or a manual publish of one channel does not affect the other channels.

![Edit plan window](../../docs/.gitbook/assets/yazilim-plan-duzenle.png)

## Plan strip

The **Scheduled publish plan** strip at the top of the channel page shows:

* the name of the channel and **Plan on N products**,
* the repeat (for example "Every day at 03:00", "Every week Mon, Thu 02:30", "Every month on the third Wednesday at 03:00"); if the plan is in the **after the catalog sync** mode, this phrase is written instead of the repeat,
* the **next run** time (**—** if the plan is off),
* the warning **Auto publishing OFF — plan will not run** if the plan is off.

Buttons on the strip (if you have change permission on the channel):

| Button | Effect |
|---|---|
| **Auto publishing** switch | When on, the scheduled job publishes the products in the plan. When off, the plan does not run; manual publishing is not affected. |
| **Edit plan** | Changes the repeat and time. |
| **Run plan now (N)** | Publishes all products in the plan right away. Disabled while the channel is locked or if there are no products in the plan. |

## Adding products to the plan

1. Select one or more products from the list (or open the **⋯** menu of the row for a single product).
2. Click **Add to scheduled plan**.
3. The confirmation window shows how many products will be added and the time of the next scheduled run: "Nothing is sent to the target now; products are published automatically in the next scheduled run."
4. Click **Save plan**.

Products already in the plan and disabled custom applications are not added to the plan; the confirmation window counts only the products that will really be added.

## Removing products from the plan

Select the products, click **Remove from plan** and confirm. Existing publications on the target are **not deleted**; the products are only not included in later scheduled runs. If you want to remove the object on the target too, also use the removal actions in the **Object on target** group.

### Removing from the plan while removing from the target

When you remove a product that is in the plan from the **Object on target** group (SCCM / Intune application or WSUS update), the confirmation window shows the **Also remove from the plan** option; it is selected by default.

* **Selected:** the product is removed from the target and taken out of the plan; the scheduled publish does not send it again.
* **Not selected:** the product stays in the plan. The next scheduled publish does not find the product on the target and publishes it again (new application / update, a new deployment if automatic deployment is on).

The option appears only if at least one of the removed products is in the plan; it does not appear when only a deployment is removed from the product list (the application stays on the target). In the **Delete deployment** action of the Maintenance window, the same logic is offered under the name **Also turn off the automatic deployment in the plan** ([Objects on the target](hedefteki-nesneler.md#delete-deployment)). If the removal cannot start, the plan does not change. If removing from the plan fails, the removal still continues and a warning is shown; remove the products from this page with **Remove from plan**.

### The run is skipped if nothing changed

If there has been no change in the catalog, plan, product customizations, related settings and watch records on the target since the previous run, and the previous run ended cleanly, the scheduled run does not start at all; it appears on the **Logs › Jobs** tab as **skipped: no change** (with its details); the plan strip on the software page shows the last run in a neutral color as **No change · last full run &lt;time&gt;**. A trigger that arrived while a run was in progress and was skipped ("already running") does not replace the result of that run in the plan strip. To catch changes made manually in the target system (SCCM, WSUS, Intune), a full run is made at least every **Full publish check interval** (default 6 hours; **Settings › General Settings › General**). Manually started publishes and **Run plan now** always run fully. Details: [General settings](../ayarlar/genel-ayarlar/genel.md#skipping-unchanged-runs).

If there are no products in the plan (for example **Remove from target** with **Also remove from the plan** emptied the plan), the run ends without products and the plan strip shows the last run as **No products in the plan**. A run that has products that are all already published says **Nothing new to send (all already published)**.

### Products already on the target

Every scheduled run checks all products in the plan. If this version of the product is already on the target (the same package), nothing is sent: no new application, no new revision and no new deployment is created. **Publication history** in the product details shows these runs as **Skipped**; consecutive skipped runs are combined into a single row and the number on the row shows how many runs skipped it ([Product details](urun-detayi.md)). The "Publish succeeded" alert is sent only when something was actually published or deployed.

If the deployment setting (SCCM automatic deployment, Intune automatic assignment) is changed later, the version already on the target is not affected: a version published without deployment is not deployed in the next run, and the deployment of a deployed version is not removed. The setting applies only to new versions. Details: [Application deployment (SCCM)](../ayarlar/dagitim-ayarlari/uygulama.md#a-change-to-the-deployment-setting-applies-only-to-new-versions), [Intune deployment](../ayarlar/dagitim-ayarlari/intune.md#an-assignment-setting-change-applies-only-to-new-versions).

## Editing the plan

In the **Edit plan** window:

| Field | Description |
|---|---|
| **Auto publishing** | Turns the plan on / off. |
| **Run after catalog sync** | When on, the plan does not run at its own time but when the catalog sync finishes; the repeat fields are hidden ([details](#after-the-catalog-sync)). When off, the repeat and time you select apply. |
| **Repeat** | **Hourly**, **Daily**, **Weekly** or **Monthly**. |
| **Every N hours** | In an hourly plan, the hours between two runs (1–23). Runs are made at this interval starting at midnight. |
| **Time** | Run time in a daily, weekly and monthly plan (HH:mm). Default 03:00. |
| **Days** | Days to run in a weekly plan; at least one day must be selected. |
| **Day of month** / **Day of week** | How the day is chosen in a monthly plan: a specific date of the month or a day of a specific week of the month (for example the third Wednesday). |
| **Day of month** | Day to run in a monthly plan (1–31). If the month does not contain this day (for example 31), the plan does not run that month. |
| **Occurrence** and **Day** | When **Day of week** is selected, which occurrence in the month (**First**, **Second**, **Third**, **Fourth** or **Last**) of which day (Monday … Sunday) to run. **Last** is the last occurrence of that day in the month; whether there are four or five of that day in the month, the last one is chosen. |
| **Day shift** | Optional, 0–30 days. Moves the run this many days after the selected day; if the shift passes the end of the month, the run moves to the next month. For example **Occurrence** second, **Day** Tuesday, **Day shift** 1: "Every month 1 day after the second Tuesday at 03:00". |

The summary line at the bottom of the window writes when the plan will run and updates as you change the setting. Examples of the monthly repeat options are on the [Schedule](../ayarlar/zamanlama.md) page.

> [!NOTE]
> Plan times are in the **server's time zone**; the window states the server's time zone. The last and next run times are shown in your computer's time.

The same settings can also be edited side by side for the four channels on the **Settings › Schedule** page ([Schedule](../ayarlar/zamanlama.md)).

### After the catalog sync

You can manage the plan's timing in the same way from two places: from the **Edit plan** window on the channel page and from the channel card on the **Settings › Schedule** page. Both use the **same component** (the **Run after catalog sync** switch, the **Repeat** / **Time** / **Days** fields when off, the same validation rules and "?" descriptions) and write the same record (auto publishing, after the catalog sync, repeat). A change you save in one appears in the other without refreshing the page; the **next run** is the same value in both places.

| Switch | How the plan runs |
|---|---|
| **On** | The channel's own time is not used; the **Repeat**, **Time** and day fields are not shown in the window. The plan runs in sequence when the catalog sync finishes: **WSUS → SCCM → Intune Updates → Intune Applications**; each channel waits for the previous one to finish. |
| **Off** | The channel runs independently: the repeat and time you select in the window apply. |

> [!WARNING]
> Entering a time in a plan while the switch is on does not start a publish at that time. To run the channel at a specific time, first turn off the **Run after catalog sync** switch, then save the time.

When the plan is in this mode, the strip writes **after the catalog sync · next run: &lt;date&gt;**. The shown time is the **start time of the catalog sync** (the next run of the catalog sync on the **Settings › Schedule** page); publishing starts not at this time but **when the sync finishes**, in the order above, so the moment the channel actually starts is later by the duration of the sync and the publish duration of the previous channels. If the catalog sync is off or its next run cannot be read, the strip shows **—**. If the plan is off, **—** is shown in both modes. The **next run** shown below planned products in the **Mode** column of the product list is the same time. If the run is missed because the scheduler is not running, the strip states the delay in the same way.

## Running the plan now

The **Run the plan now** window shows the warning "N products in the plan will be published to …. The job runs in the background.". When you click **Start → target**, publishing starts and is followed in the publish window ([Publish window and lock](yayin-penceresi-ve-kilit.md)).

Running the plan does **publishing and deployment** together: if automatic deployment / assignment is defined in the deployment settings (or the product's custom settings), a deployment is also created for the published products.

## What happens while the plan runs?

* When the plan starts, the channel is locked; the lock strip appears on the page and a new publish cannot be started on this channel. Other channels are not affected.
* If the plan takes longer than **Schedule process timeout (hours)** on the **Settings › General Settings › General** page, it is stopped; so a hanging publish does not block later plans.
* If the plan is active but there are no products in it, or the channel is locked by another publish, the run is skipped and written to the records. There are ready-made alert rules for these cases ("Plan is empty", "Publish skipped: channel locked").
* The result is written to the row of every product as "scheduled"; details are on the **Logs › Publish** tab.

> [!WARNING]
> Scheduled plans are run by the Easy2Patch service. If the service is stopped, plans do not run. Check the service status in the **Service** card of the **Settings › Schedule** page.
