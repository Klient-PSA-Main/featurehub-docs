---
title: "How can I track variations in fields' values?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LILrCAO"
keywords: "field history tracking, track field changes, audit field value changes, who changed a field, field history related list, set history tracking, track project field changes, history retention 18 months, monitor field edits, enable history tracking, change log fields"
---

# How can I track variations in fields' values?

> **Field History Tracking** is a Salesforce feature that is available on each and every object. However, it is not enabled by default. Here's how you can use this feature accumulate historical data on any object. > **Note

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LILrCAO)*

---

## Question

How can I track variations in fields' values?

## Answer

**Field History Tracking** is a Salesforce feature that is available on each and every object. However, it is not enabled by default. Here's how you can use this feature accumulate historical data on any object.

> **Note: **The instructions below are for Klient Projects, but you can follow the same steps to enable the feature on any other Klient object.

1. Go to **Setup **> **Object Manager** > **Klient Projects** > **Details**.
2. Make sure that the **Track Field History** box is checked. If not, click the **Edit **button and enable Track Field History.

![Image_2022-08-08_16-12-49.png](https://krowsoftware--c.na152.content.force.com/sfc/servlet.shepherd/version/download/0684z00000IWEVu?asPdf=false&operationContext=CHATTER)

1. Go to **Fields & Relationships** and click **Set History Tracking**.

![Image_2022-08-08_16-13-55.png](https://krowsoftware--c.na152.content.force.com/sfc/servlet.shepherd/version/download/0684z00000IWEWT?asPdf=false&operationContext=CHATTER)

1. This page contains all of the Klient Project fields for which you can track history. Select all the desired fields and click **Save**.

![Image_2022-08-08_16-15-17.png](https://krowsoftware--c.na152.content.force.com/sfc/servlet.shepherd/version/download/0684z00000IWEWi?asPdf=false&operationContext=CHATTER)

There are a few limitations related to field history tracking:

- You can track history for a maximum of **20 fields** per object.
- **Formula** or **roll-up summary** fields cannot be tracked.
- Values are not saved for text fields of **over 255 characters**. For large text fields, Salesforce will log that there was a change, but not the actual content.
- Values are not saved for **multi-select picklists**. Just like large text fields, multi-select picklists do not have their values recorded but Salesforce will track that they were edited.
- Precision **up to the second** can lead to out-of-order history. For all Salesforce objects, the **Created Date** field only stores a datetime recorded down to the second. Since the Created Date represents the time the change was made, changes made within the same second may appear out of order. This isn't usually an issue, but can be confusing when a trigger updates multiple values, as it may be impossible to tell the order in which specific changes happened.
- Salesforce only allows you to store history tracking for a limited period. Here's how it works:

  - **Last 18 months**: You can access the last 18 months directly in your org via related lists and reports.
  - **From 18-24 months**: Salesforce retains this data, but you have to use Data Loader or the API to access it.
  - **Beyond 24 months**: Salesforce does not retain this data.

It is often convenient to show history tracking directly on the object page. To do so, navigate to **Page Layouts** and click the page layout where you'd like to add the historical data. Then, select the **Related Lists** option, locate **Klient Project History**, and drag-and-drop that related list into your page layout. Don't forget to **Save**!

![Image_2022-08-08_16-25-08.png](https://krowsoftware--c.na152.content.force.com/sfc/servlet.shepherd/version/download/0684z00000IWEaQ?asPdf=false&operationContext=CHATTER)

This will add to your Klient Project page a related list of all changes to one of the tracked fields.

![Image_2022-08-08_16-27-52.png](https://krowsoftware--c.na152.content.force.com/sfc/servlet.shepherd/version/download/0684z00000IWEbd?asPdf=false&operationContext=CHATTER)

You can also create reports based on historical data. Salesforce offers built-in reports for history tracking. If you've enabled field history tracking on an object, a new history report type will appear.

> **Note: **By default, when creating a report, Salesforce shows you the report types that you've recently used. Make sure to select **All **to find the new **Klient Project History** report type.
![Image_2022-08-08_16-39-33.png](https://krowsoftware--c.na152.content.force.com/sfc/servlet.shepherd/version/download/0684z00000IWEgw?asPdf=false&operationContext=CHATTER)
