---
description: Learn why routes might not look correct at first glance.
---

# The route MileView Tracker produced doesn't look correct

If the route looks off, here's why and what you can do.

## How MileView records a route

Between drives GPS is off. When you start driving, GPS turns on and MileView records the drive until you stop for more than 3 minutes.

To save battery, MileView keeps a point of the route every 100 meters, at turns and at least once a minute. On the map the route can look a little straighter than the road, but the distance is measured from every GPS reading, so your miles are counted in full.

The drive card shows how the distance was measured, for example **Matched to roads** or **GPS only · not matched to roads**.

## Where GPS is weak

In tunnels, underground parking and other covered places, your iPhone can't see GPS satellites:

* If there's no GPS for 5 minutes, MileView ends the drive at the last point it had.
* If a drive starts a little after you pulled away, MileView draws its start from where you parked. The drive card then shows **Added from where you parked**.
* If MileView gets nothing from a drive for an hour, the drive ends at its last point and the card shows **Recording cut short**.

## Improving accuracy

* **Location:** allow **Always**, with **Precise Location** turned on. Without Precise Location, iOS gives MileView only an approximate location.
* **Motion & Fitness:** helps MileView tell driving from walking and find drives the GPS missed.

[More about drive detection](../drive-detection-best-practices.md)

## Fixing a drive

You can't change the route of a recorded drive. If it's wrong, delete the drive and [add it by hand](../manual-drives.md).

If you have privacy concerns, read [where we store your data](../your-privacy-and-where-we-store-your-data.md).
