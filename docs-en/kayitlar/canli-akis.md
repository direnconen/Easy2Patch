# Live stream

[Türkçe](../../docs/kayitlar/canli-akis.md)

The **Logs › Live stream** tab shows the events that occur in Easy2Patch in real time: publish steps and progress, job runs, alerts and errors. Use it to follow a publish or a problem as it happens.

## Connection status

The status of the live connection is shown at the top of the tab: **Connected**, **Connecting**, **Reconnecting**, **Not connected** or **Connection unavailable**. If the connection drops, it is retried automatically ("The live connection could not be established; it will retry automatically.").

> [!NOTE]
> The live stream uses a WebSocket connection. If there is a reverse proxy or load balancer in front of Easy2Patch, make sure WebSocket connections are allowed. The WebSocket Protocol feature must be installed in IIS ([System requirements](../baslarken/sistem-gereksinimleri.md)).

## Usage

| Item | Effect |
|---|---|
| Level filter | **All**, **Info**, **Warning**, **Error**. |
| **Pause** / **Resume** | Freezes the stream. While paused, it shows "Stream paused; new events keep collecting in the background."; when you resume, the collected events are added. |
| **Clear** | Removes the lines on the screen (does not touch the records). |
| **Copy** | Copies the visible lines to the clipboard. |

At most 500 lines are kept on the screen ("N / 500 lines"); older ones drop off the screen but remain in the records. Publish progress lines show the channel, ticket ID, progress bar and percentage.

While the stream is empty, it shows "New events appear here as they arrive.". Text in the live stream is always shown in your interface language.
