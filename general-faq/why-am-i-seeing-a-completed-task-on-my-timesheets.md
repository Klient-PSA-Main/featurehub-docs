---
title: "Why am I seeing a completed Task on My Timesheets?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkF4CAK"
keywords: "completed task still on timesheet, hide finished tasks from timesheet, done task showing in time entry, remove completed task from timesheet, disable completed tasks, closed task in timesheet, why completed task appears, task marked complete still visible, complete checkbox timesheet, timesheet showing old tasks"
---

# Why am I seeing a completed Task on My Timesheets?

> There are two possible reasons why Completed Klient Tasks could be selectable when entering time on **My Timesheets**. **Disable Completed Tasks Custom Setting** Completed Tasks are not automatically removed from time en

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkF4CAK)*

---

## Question

A Klient Task marked as **Completed** is still available on My Timesheets. Why is that?

## Answer

There are two possible reasons why Completed Klient Tasks could be selectable when entering time on **My Timesheets**.

**Disable Completed Tasks Custom Setting**
Completed Tasks are not automatically removed from time entry interfaces. However, organizations can hide completed tasks from My Timesheets with the **Klient Timesheet Configuration** custom setting **Disable Completed Tasks**.

This custom setting prevents users from accessing completed tasks when they log time. To verify if this setting is already in use, a system administrator must navigate to **Setup > Custom Settings > Klient Timesheet Configuration > Manage**, then ensure that the box next to **Disable Completed Tasks** is checked.
![rtaImage.jpg](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIe&feoid=00N1P00000A2Sfm&refid=0EMN3000002Zac9)

> **Note:** If your organization is using profile-specific or user-specific custom settings data sets, make sure to review and adjust these as needed.

**Task Completed Checkbox**
Typically, when a Klient Task's status is set to **Completed**, Klient automatically fills the **Completion Date** field and checks the **Complete **box. The Completecheckbox is the one used by the **Disable Completed Tasks** setting described above. If a task's Status indicates that it is completed, but the Complete checkbox isn't checked, then the task will continue to show on My Timesheets. This can happen when Task Statuses have been personalized. Klient will only consider the native **Completed **Task Status and will not automatically fill the Completion Date and the Complete checkbox if you are using custom task statuses such as *Complete* or *Done*.

![Image_2022-04-11_09-48-57.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIe&feoid=00N1P00000A2Sfm&refid=0EMN3000002ZZUo)
