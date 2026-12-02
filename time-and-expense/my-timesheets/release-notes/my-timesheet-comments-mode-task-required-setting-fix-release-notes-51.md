---
title: "My Timesheet - Comments Mode Task Required Setting Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjeMKAS"
keywords: "My Timesheet, Comments Mode, Task Required, timesheet configuration, task is required error, save comment, Disable Task, Salesforce PSA"
---

# My Timesheet - Comments Mode Task Required Setting Fix - Release Notes - 51.11

> Fixed: Comments Mode on My Timesheet now honors the Task Required timesheet configuration setting, so you can save comments without a task when tasks aren't required.

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjeMKAS)*

---

Release 51.11 — Fix

# My Timesheet: Comments Mode Honors the "Task Required" Setting

**Fixed:** Comments Mode on My Timesheet now respects your Timesheet Configuration **Task Required** setting, matching the regular timesheet grid. Previously Comments Mode always required a task, so saving or updating a comment failed with a "task is required" error even when your configuration did not require tasks. Now, when Task Required is off (or Disable Task is on), you can save and update comments without selecting a task. This release also corrects the project selector to show its "Select a Project" placeholder.

#### 🚨 Upgrade Considerations 🚨

- **Behavior now follows your existing configuration.** Comments Mode reads the Timesheet Configuration settings *Task Required* (`Krow__Task_Required__c`) and *Disable Task* (`Krow__Disable_Task__c`) instead of always requiring a task.
- **What changes for your users:** In orgs where Task Required is off or Disable Task is on, users can now save and update comments without selecting a task — entries that the old behavior blocked will now save. Orgs that do require tasks see no change.
- **Action:** No configuration is needed, but confirm that *Task Required* is set the way you intend before upgrading, since it now governs Comments Mode as well. Location: Setup → Custom Settings → Timesheet Configuration.

*Release 51.11*
