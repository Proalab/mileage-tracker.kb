---
description: Save places, and let rules and working hours classify drives for you on the web
---

# Places and rules on the web

Rules classify new drives for you, so you only look at the drives no rule covers. A rule works with a place you saved, or with your working hours.

## Places

Open **Setup** > **Places**.

<figure><img src="../.gitbook/assets/web-places.png" alt="The Places page: Home with no rule, and Storage with the rule From or to here: Business, 2 earlier drives that fit it and Apply"><figcaption><p>Places, one with a rule</p></figcaption></figure>

### Add a place

1. Click **Add place**.
2. In **Address**, search for the address and pick it.
3. Check the **Name** and, if you need, the **Radius, m**: drives that start or end this close to the address count as at this place. It's 150 m unless you change it, and can be from 50 to 1000 m.
4. Click **Add place**.

You can also save a place from a drive: open the drive and click **Save place** next to **From** or **To**. Or switch the page to **Map** and right-click the map where the place is.

### Edit or delete a place

In the place's menu, choose **Edit** or **Delete**. If you move a place to another address, its rules move with it. Drives that a rule has already marked keep their category when you change or delete the rule or the place.

To stop a rule without deleting it, turn off its **On** switch.

## Rules

### Add a rule for a place

1. On **Places**, open the place's menu and choose **Rules**.
2. In **Drives**, choose **From here**, **To here** or **From or to here**.
3. In **Other end**, leave **Anywhere**, or choose another place to make a rule for drives between the two, for example from home to the warehouse.
4. In **Marks as**, choose the category, and if you want, a **Purpose**.
5. Click **Add rule**.

If drives you haven't classified yet fit the new rule, MileView offers to classify them: click **Apply**. It works on the drives of this tax year and doesn't change drives you've classified yourself.

### All your rules

Open **Setup** > **Rules** to see what your rules did in the last 7 days and every rule you have. Rules between two places are checked first, then other place rules, then working hours. If two rules disagree about a drive, MileView leaves it for you and tells you which rules disagree.

## Working hours

Working hours classify drives that start and end within the hours you set, for example Monday to Friday, 9 AM to 5 PM, as **Business**.

<figure><img src="../.gitbook/assets/web-working-hours.png" alt="The Rules page: place rules, and working hours by day with Add hours and Classify drives by working hours"><figcaption><p>Rules and working hours</p></figcaption></figure>

1. Open **Setup** > **Rules** and turn on **Classify drives by working hours**.
2. Click **Add hours**, choose the **Day**, **From** and **To**, the **Category**, and if you want, a **Purpose**.
3. Repeat for each workday.

A drive that starts before or ends after your hours isn't classified by them. After you change your hours, MileView offers to **Apply** them to unclassified drives of this tax year.

{% hint style="info" %}
Rules never change a drive you classified yourself. They only classify new drives, and the unclassified ones you choose to apply them to.
{% endhint %}

The same places, rules and hours work in the app. [Classification in the app](../drives-classification/automatic-drives-classification-and-classification-rules.md)
