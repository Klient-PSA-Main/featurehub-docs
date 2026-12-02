---
title: "How can I see which lines are related to Time Offs on the Timesheet Mass Approval tool?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PxJzCAK"
keywords: "pto rows in bulk approval, identify vacation entries when approving timesheets, blank project rows on approval screen, holiday lines timesheet, roll-up summary is from pto, mass approve time off, why do some approval rows have no project, flag time off on timesheet approval, is from holiday field, distinguish pto from worked hours, mass timesheet field set, approve multiple timesheets at once"
---

# How can I see which lines are related to Time Offs on the Timesheet Mass Approval tool?

> First, make sure that the **Klient Timesheet Configuration** custom setting Project Required is set to TRUE. This ensures that 'standard' Timesheet entries always have a related Project. As a result, any line where no Pr

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PxJzCAK)*

---

## Question

In the **Timesheet Mass Approval** tool, certain rows have no defined Project or Account, suggesting that they come from a Time Off or Holiday.

Is there a cleaner way to see which lines are coming in from Time Offs?

## Answer

First, make sure that the **Klient Timesheet Configuration** custom setting Project Required is set to TRUE.
This ensures that 'standard' Timesheet entries always have a related Project.
As a result, any line where no Project is specified comes from a Time Off or Holiday.

There is a quick trick that can help you see Time Offs on the Timesheet Mass Approval tool and in other places. Simply follow the instructions below

First, create 3 customs field on the Timesheet object:

1. **Is From PTO**

  - A roll-up summary of child Timesheet Detail records' **Is From PTO** fields.

2. **Is From Holiday**

  - A roll-up summary of child Timesheet Detail records' **Is From Holiday** fields.

3. **Is From PTO or Holiday**

  - Formula
  - Checkbox
  - Checked if **Is From PTO + Is From Holiday > 0**

Next, add the new **Is From PTO or Holiday** field to the Timesheet Approval field set to display it on the Mass Approval tool:

1. Go to **Setup > Object Manager > Timesheet > Field Sets > MassTimeSheetFieldSet**.
2. Add the **Is From PTO or Holiday** field at the desired position.
3. Click **Save**.

Here are a few screenshots to help you visualize this :

![Image_2023-08-25_11-11-10.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000VpX4K?asPdf=false&operationContext=CHATTER)

![Image_2023-08-25_11-12-58.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000VpX33?asPdf=false&operationContext=CHATTER)

![Image_2023-08-25_11-13-30.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000VpX5r?asPdf=false&operationContext=CHATTER)

Result:

![Image_2023-08-25_11-13-48.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000VpX69?asPdf=false&operationContext=CHATTER)

**Note:** You must grant **Read** field permissions to all your employee users for those new custom fields.
