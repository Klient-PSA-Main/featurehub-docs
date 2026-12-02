---
title: "Klient PSA User Deactivation — Step-by-Step Checklist"
type: "FAQ"
feature: "User Management"
category: "Klient PSA Basics"
published: "2026-11-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AtJNKA0"
keywords: "user deactivation, deactivate user, offboarding, resource deactivation, Klient PSA administration, freeze user, remove license, pending approvals, scheduled apex jobs, approval process, Klient Admin user, psusername, Klient Support user, remove Klient user, deactivate Klient Admin"
---

# Klient PSA User Deactivation — Step-by-Step Checklist

> Step-by-step checklist for safely deactivating a Klient PSA user — covers freezing access, resource cleanup, pending approvals, project manager transfer, automations, and license removal.

*FAQ · [User Management](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AtJNKA0)*

---

## Question

What steps should I follow to safely deactivate a user in Klient PSA?

## Answer

Follow these steps in order to safely deactivate a Klient PSA user while preserving data integrity, clearing pending approvals, and freeing the license.

**1. Freeze the User First**
In **Setup **> **Users**, click **Freeze **on the user's record immediately. This prevents all access while you work through the rest of the checklist — without requiring immediate deactivation. If you later need to log in as the user to clear pending approvals, temporarily unfreeze, complete the action, then re-freeze or proceed to deactivation.

**2. Resource Record**

1. Set **Utilization End Date **to the last day worked. This caps utilization calculations at the correct date.
2. Set **Active **to false on the Resource record.

**3. Pending Approvals (Timesheets, Expenses, and Time Off)**
All three types must be resolved before deactivation. An approval stuck in Submitted with a deactivated submitter cannot be processed normally.

**If the user is still available**: Ask them to submit or recall all pending Timesheets, Expense reports, and Time Off requests.

**If the user has already left**: Go to **Setup **> **Users **and use **Login As** to log in as the departing user. If the account was previously frozen, unfreeze it temporarily, complete the action, then re-freeze or deactivate immediately. Do not leave the account unfrozen unattended.

To find all pending items, query:

- `Krow__Timesheet__c `where `Krow__Approval_Status__c = 'Submitted'`
- `Krow__Expense_Krow__c` where `Krow__Approval_Status__c = 'Submitted'`
- `Krow__Time_Off__c` where `Krow__Approval_Status__c = 'Submitted'`
- `ProcessInstance `where `Status = 'Pending`' — confirms which records are actively in an approval workflow

**4. Project Manager Transfer**

1. Find all active Projects where this user is the project owner.
2. Reassign the project to a new owner. Klient automatically creates a Project Assignment for the new project owner on save — no manual step needed.
3. Verify by searching for Project Assignment records where** Is Owner** is true still linked to the departing resource.

**5. Approval Process — Hardcoded Approvers**

1. Go to **Setup **> **Process Automation** >** Approval Processes** and review every active approval process covering objects this user interacted with (Timesheets, Expenses, Time Off, Projects).
2. Inspect each step for approvers set as a specific named user rather than a role, queue, or manager hierarchy — the departing user may be hardcoded directly.
3. For in-flight approvals already assigned to this user: use **Login As** to log in and approve or reject those items directly.
Update any hardcoded steps to a role, queue, or dynamic assignment before deactivating.

**6. Automations and Scheduled JobsScheduled Apex Jobs**
Go to **Setup **> **Apex Jobs** (or query `CronTrigger` where `OwnerId` matches the user). Scheduled jobs run in the context of the user who scheduled them and fail silently after deactivation. Abort each job and reschedule it under an active admin user.

**Scheduled Flows**
Check **Setup **> **Process Automation** >** Scheduled Jobs** for any flows running as this user. Best practice: configure an **Apex Exception Email **in Setup so flow errors go to a monitored team inbox rather than the flow's last-modified-by user.

**Reports and Dashboards**
Find any reports or dashboards using this user as the **Running User**. Update each to an active admin or service account — a deactivated running user causes dashboards to return no data without a visible error.

**Workflow Rules and Process Builder**
Check for any rules configured to send email **from **this user as the sender. Update to an active user or an org-wide email address.

**7. Deactivate the Salesforce User**
Once all steps above are complete: **Setup **> **Users**, open the record, uncheck **Active**, and save.

**8. Remove the Klient License**
On the user record, scroll down to **Managed Packages**, locate Klient PSA and click **Remove** to free the seat for future use.

**Post-Deactivation Check (within 24 hours)**

- No scheduled Apex jobs failing (Setup > Apex Jobs)
- No reports or dashboards returning unexpected empty results
- No approval processes with stalled submissions

*Is your whole company leaving Klient PSA, not just one person? See [What should I do with my data if my company stops using Klient PSA?](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dtMP0AY)*

Follow these steps in order to safely deactivate a Klient PSA user while preserving data integrity, clearing pending approvals, and freeing the license.

## 1. Freeze the User First

In **Setup > Users**, click **Freeze** on the user's record immediately. This prevents all access while you work through the rest of the checklist — without requiring immediate deactivation. If you later need to log in as the user to clear pending approvals, temporarily unfreeze, complete the action, then re-freeze or proceed to deactivation.

## 2. Resource Record

1. Set **Utilization End Date** to the last day worked. This caps utilization calculations at the correct date.
2. Delete or clear the **Weekly Schedule** linked to this resource.
3. Remove any **holiday exceptions** linked to the resource.
4. Set **Active** to false on the Resource record.
5. Enable **Exclude from Utilization** — excludes this resource from utilization calculations going forward.
6. Enable **Exclude From Missing Timesheet** — stops the system from generating missing timesheet alerts for this person.

## 3. Pending Approvals (Timesheets, Expenses, and Time Off)

All three types must be resolved before deactivation. An approval stuck in Submitted with a deactivated submitter cannot be processed normally.

**If the user is still available:** Ask them to submit or recall all pending Timesheets, Expense reports, and Time Off requests.

**If the user has already left:** Go to **Setup > Users** and use **Login As** to log in as the departing user. If the account was previously frozen, unfreeze it temporarily, complete the action, then re-freeze or deactivate immediately. Do not leave the account unfrozen unattended.

To find all pending items, query:

- `Krow__Timesheet__c` where `Krow__Approval_Status__c = 'Submitted'`
- `Krow__Expense_Krow__c` where `Krow__Approval_Status__c = 'Submitted'`
- `Krow__Time_Off__c` where `Krow__Approval_Status__c = 'Submitted'`
- `ProcessInstance` where `Status = 'Pending'` — confirms which records are actively in an approval workflow

## 4. Project Manager Transfer

1. Find all active Projects where this user is PM.
2. Reassign the PM field to the new owner. Klient automatically creates a Project Assignment for the new PM on save — no manual step needed.
3. Verify by searching for Project Assignment records where **Is Owner** is true still linked to the departing resource.

## 5. Approval Process — Hardcoded Approvers

1. Go to **Setup > Process Automation > Approval Processes** and review every active approval process covering objects this user interacted with (Timesheets, Expenses, Time Off, Projects).
2. Inspect each step for approvers set as a specific named user rather than a role, queue, or manager hierarchy — the departing user may be hardcoded directly.
3. For in-flight approvals already assigned to this user: use **Login As** to log in and approve or reject those items directly.
4. Update any hardcoded steps to a role, queue, or dynamic assignment before deactivating.

## 6. Automations and Scheduled Jobs

### Scheduled Apex Jobs

Go to **Setup > Apex Jobs** (or query `CronTrigger` where `OwnerId` matches the user). Scheduled jobs run in the context of the user who scheduled them and fail silently after deactivation. Abort each job and reschedule it under an active admin user.

### Scheduled Flows

Check **Setup > Process Automation > Scheduled Jobs** for any flows running as this user. Best practice: configure an **Apex Exception Email** in Setup so flow errors go to a monitored team inbox rather than the flow's last-modified-by user.

### Reports and Dashboards

Find any reports or dashboards using this user as the **Running User**. Update each to an active admin or service account — a deactivated running user causes dashboards to return no data without a visible error.

### Workflow Rules and Process Builder

Check for any rules configured to send email **from** this user as the sender. Update to an active user or an org-wide email address.

## 7. Deactivate the Salesforce User

Once all steps above are complete: **Setup > Users**, open the record, uncheck **Active**, and save.

## 8. Remove the Klient License

In **Setup > Installed Packages > Manage Licenses**, remove the Klient license from this user to free the seat for future use.

## Post-Deactivation Check (within 24 hours)

- No scheduled Apex jobs failing (Setup > Apex Jobs)
- No reports or dashboards returning unexpected empty results
- No approval processes with stalled submissions

*Is your whole company leaving Klient PSA, not just one person? See [What should I do with my data if my company stops using Klient PSA?](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dtMP0AY)*
