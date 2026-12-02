---
title: "Why don't I see Holidays on My Timesheets?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKWUCA4"
keywords: "holidays missing from timesheet, public holidays not showing, statutory holidays timesheet, holiday schedule not appearing, bank holidays timesheet, holiday hours missing, timesheet not showing holidays, configure holidays on timesheet, holiday not populating, work schedule holidays, why no holidays on timesheet"
---

# Why don't I see Holidays on My Timesheets?

> There are several settings and configurations that determine what you see on My Timesheets. First of all, in order to see holidays on My Timesheets, the Project Resource needs a Work Schedule that is linked to a **Holida

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKWUCA4)*

---

## Question

I can't see any holidays on My Timesheets. What might be the issue?

## Answer

There are several settings and configurations that determine what you see on My Timesheets.

First of all, in order to see holidays on My Timesheets, the Project Resource needs a Work Schedule that is linked to a **Holiday Schedule**. To configure this:

1. Navigate to the desired **Project Resource** record.
2. In the Related List, click on the **Work Schedule** record assigned to this resource.

  - A Project Resource can only have one assigned Work Schedule.

3. Remove any **Holiday Schedule**, if any, and click **Save**.
4. Wait about 30 seconds for the process to complete.
5. Select the desired **Holiday Schedule** and click **Save**.

You should also make sure that the following fields are properly configured for the **Project Resource**:

1. Navigate to the desired **Project Resource** record.
2. Verify that the **Timesheet User** field is checked.
3. Verify that an *active *User is specified in the **User** field.

Once the Project Resource is properly linked, verify that each **Holiday Date** on the Holiday Schedule has a specified number of **Hours Worked**:

1. Navigate to the desired **Holiday Schedule** record.
2. Click **View All** under the list of related Holiday Dates.
3. For each Holiday Date, verify that the value in the **Hours Worked** field corresponds to the number of hours in a normal working day.

Finally, make sure that the **Include Holidays on Timesheets** custom setting is enabled:

1. Go to **Setup**.
2. Search for **Custom Settings** in the Quick Find box.
3. Locate **Klient Timesheet Configuration** in the list and click **Manage**.
4. Click **Edit** to modify the settings.
5. Check the box next to **Include Holidays on Timesheets**.
6. Click **Save**.
