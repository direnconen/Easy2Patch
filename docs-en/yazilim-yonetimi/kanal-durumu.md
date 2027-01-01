# How to read the channel status

[Türkçe](../../docs/yazilim-yonetimi/kanal-durumu.md)

The **status card** and **plan strip** at the top of a software channel page (Applications (SCCM), Updates (WSUS), Intune Applications, Intune Updates) are visible as soon as the page opens. Heavy calculations (product counts, filter lists) are read separately and in parallel; the top section does not wait for them.

## What you see while the page opens

* **Plan strip**: a placeholder stays in place until the data arrives. States such as **Auto publishing OFF**, product count **0** or **No recurrence defined** are shown only if the plan really is like that. If the plan cannot be read, the strip shows **—** and a **Try again** button.
* **Connection chip**: if the state is not yet known, an empty placeholder is shown.
* If there is a last known state from a previous visit (up to 24 hours), the page draws it at once, **faded**. When the server responds, the real state replaces it and the fading is removed.

## Last known state

While the connection is being tested again (after the application restarts or when a test is delayed), the chip shows the last known result with its time, faded, and a small **updating…** icon spins next to it:

| Chip | Meaning |
|---|---|
| **Connection healthy · last check 21:04** (faded) | The last definite result was healthy; it is being verified again. |
| **Connection problem · last check 21:04** (faded) | The last definite result was a problem; it is being verified again. |
| **Ready to publish · verifying** | The last known state is ready; verification is running. |
| **Cannot publish · no connection · verifying** | The last known state was no connection; verification is running. |
| **Testing connection** | No result is known yet (first setup). |

Publish buttons are disabled only when the connection definitely cannot be made; a faded (not yet verified) state does not disable the buttons. If a publish is running, **Publishing in progress** and the channel lock always come from the server; they are not drawn from the last state stored in the browser.

## How often is the connection tested?

Easy2Patch lightly tests each channel's connection in the background at an interval between 60 and 120 seconds (default 90 s), even when the page is not open. So the result is ready when you open the page; opening the page does not start or wait for a test. If the channel's target is not set or is not covered by the license, no request is sent to it. The interval is changed with the `Connections:KeepAlive:IntervalSeconds` setting (60–120); the `Connections:KeepAlive:Enabled` setting turns it off.

The duration of each test is written to the Performance log as a `probe <channel> status=ok|failed|transient ms=… trigger=keepalive|warmup|manual|request` line; a test that takes longer than 5 seconds is marked **SLOW**. A test with a delayed response is not counted as a **Connection problem**; it is shown as **testing** for three minutes.

## Speed of the status endpoint

The status section comes from server memory and does not wait for the database: plan and target information is kept in memory for 30 seconds and refreshed at once when the plan is saved or a change is made from this page; the lock is refreshed every 3 seconds. The top section of the page opens quickly even when the database is busy. If the server has not been able to read the plan information yet (for example, the application has just started), the top section stays as a placeholder and is asked again every few seconds.
