---
title: "How can I add a Klient Project field to the Baseline record?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL5eCAG"
keywords: "add field to baseline, baseline field set, custom field on project baseline, baseline missing field, copy project field to baseline, baseline snapshot field, duplicate field baseline object"
---

# How can I add a Klient Project field to the Baseline record?

> You can add any custom field of the Klient Project object to a Baseline by adding it to the **Baseline field set**: 1. Navigate to **Setup > Object Manager > Klient Project > Field Sets > Baseline**. 2. Click and drag th

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL5eCAG)*

---

## Question

How can I add a Klient Project field to the Baseline record?

## Answer

You can add any custom field of the Klient Project object to a Baseline by adding it to the **Baseline field set**:

1. Navigate to **Setup > Object Manager > Klient Project > Field Sets > Baseline**.
2. Click and drag the field at the desired position in the field set.
3. Click **Save**.

![Image_2023-02-16_09-14-49.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQa&feoid=00N1P00000A2Sfm&refid=0EMN30000082Y93)

Next, you must create a duplicate of your field on the **Project Baseline **object. The duplicate needs to have the exact same field format and API name as the Klient Project field for the baseline process to be able to store the value from the custom field on new Baseline records.

1. Navigate to **Setup > Object Manager > Project Baseline > Fields & Relationships**.
2. Click **New** in the top right corner.
3. Select the **data type** of the original Klient Project field and click **Next**.
4. Enter the **name** of the original Klient Project field, add a description and help text if desired, and click **Next**.
5. Click **Next** again, then click **Save**.
