---
description: How MileView finds drives it didn't record, and how to add them to your log
---

# Missed drives

Sometimes iOS doesn't let MileView record a drive, for example right after your iPhone restarts or in Low Power Mode. Your iPhone's motion sensor still notices the driving. MileView compares it with the drives it recorded, and when it finds driving that isn't in your log, it shows it as a missed drive.

## Where to find them

Open the **Drives** screen. Missed drives wait in the **Missed** section at the top, above **Unclassified**. Each one shows the day, the time and how long you drove, and where MileView thinks you went: **From**, **To**, and **Via** for a round trip.

<figure><img src=".gitbook/assets/iphone-drives-missed.png" alt="Missed drives at the top of the Drives screen, each with From and To, Add Drive and Not a Drive" width="188"><figcaption><p>Missed drives on the Drives screen</p></figcaption></figure>

A missed drive usually shows up a few minutes after you open MileView. While MileView is still checking it, you may see the banner **Driving Wasn't Recorded**.

## Add a missed drive

1. Check **From** and **To**. These are guesses, for example where your previous drive ended and where your next one started. To change one, tap it and search for an address, pick a saved place or tap **Use Current Location**. If MileView doesn't know a place, it shows **Choose…**.
2. If you started and ended at the same place, for example a round trip from home, choose where you went in **Via**.
3. Tap **Add Drive**.

MileView works out the distance along the route. The drive then waits under **Unclassified**, so you can make it **Business** or **Personal** like any other drive. Its card says **Added manually · distance by route**.

The times of a missed drive come from your iPhone and can't be changed. If they're wrong, tap **Not a Drive** and [add the drive by hand](manual-drives.md) instead.

## Dismiss a missed drive

If you weren't driving, for example you were on a bus, tap **Not a Drive** and confirm. This can't be undone.

## Good to know

* MileView finds missed drives from the last 7 days. Older driving can't be found, so answer them at least once a week. The [weekly reminder](notifications.md) tells you when some are waiting.
* A missed drive needs at least 2 minutes of driving.
* Driving while recording is paused, while you're signed out, or during a manual recording isn't shown as missed.
* MileView needs **Motion & Fitness** to notice driving. Check it in **Settings** > **Drive Detection**.
* If MileView recorded the drive after all, the missed drive disappears on its own.

You can answer missed drives on the [web dashboard](web-dashboard/drives.md#missed-drives) too.

{% hint style="info" %}
Missed drives often? Something keeps MileView from recording. [Here's what to check](faq/mileview-didnt-record-my-drive.md)
{% endhint %}
