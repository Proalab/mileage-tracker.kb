---
description: How to make sure MileView records every drive
---

# Drive detection best practices

MileView records your drives in the background, without your help. For that, your iPhone needs to let it.

## Permissions and settings

Allow MileView:

* **Location: Always**, with **Precise Location** turned on. iOS asks twice: first choose **Allow While Using App**, then **Change to Always Allow**.
* **Motion & Fitness**. It helps MileView tell driving from walking and find drives the GPS missed.
* **Notifications**, so MileView can tell you when drive detection stops working.

<figure><img src=".gitbook/assets/iphone-drive-detection.png" alt="Settings, Drive Detection: Location Always and Precise, Motion & Fitness, Background App Refresh and Notifications, all checked" width="188"><figcaption><p>Drive Detection when everything is set</p></figcaption></figure>

Also keep these turned on in the iPhone **Settings** app:

* **Location Services** for the whole iPhone.
* **Background App Refresh**: both the main switch and the one for MileView (**General** > **Background App Refresh**).

To check everything at once, open **Settings** > **Drive Detection** in MileView. It shows **On**, **Needs Attention** or **Paused**, with a row for Location, Motion & Fitness, Background App Refresh and Notifications. Tap **Allow** next to anything that's missing.

## When something is wrong

The **Auto-record** button at the top of the **Drives** screen turns red with a warning sign, and a banner under the title says what's wrong, for example **Precise Location Is Off** or **Background App Refresh Is Off**. Tap **Fix in Settings** to open the right iPhone setting. MileView also sends you a notification about it, at most once a day.

## Habits that help

* **Low Power Mode** turns off Background App Refresh, and drives can be missed. While it's on, MileView shows **Low Power Mode Is On**.
* **After you restart your iPhone, unlock it once.** Until then, iOS doesn't let MileView record.
* **Stay signed in.** MileView doesn't record drives while you're signed out.
* **Keep MileView signed in on the iPhone you carry in the car**, and only there. [More](use-mileview-mileage-tracker-on-multiple-devices.md)
* **Don't delete MileView while it has drives it hasn't sent yet.** [More](using-mileview-tracker-without-an-internet-connection-offline-mode.md)

## If a drive was missed

MileView compares your iPhone's motion data with the drives it recorded. When it finds driving that isn't in your log, it shows it under **Missed** on the **Drives** screen. Tap **Add Drive** to add it to your log, or **Not a Drive** to dismiss it.

You can also [add a drive by hand](manual-drives.md).

## If an extra drive was recorded

Rides as a passenger look like driving to your iPhone. [Here's what to do](why-did-mileview-tracker-catch-an-extra-drive.md)
