---
title: "💡 My Deadlines - Manager View - Release Notes - 51.11"
type: "Release Notes"
feature: "My Deadlines"
category: "Project Management"
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AhdBKAS"
keywords: "My Deadlines, Manager View, view picker, team deadlines, view team tasks, manager team view, My Team incl me, own deadlines default, direct reports, Klient PSA, task management"
---

# 💡 My Deadlines - Manager View - Release Notes - 51.11

*Release Notes · [My Deadlines](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AhdBKAS)*

---

**Release 51.11**

# My Deadlines: Manager View — See Your Whole Team's Deadlines

Managers can now see their team's deadlines right inside **My Deadlines**. A new **view picker** sits in the header, between the **Filter** and **Preset** buttons. It opens on **your own deadlines** — so your view starts exactly as it always has — and lets you switch to **My Team (incl. me)**, combining your tasks with your team's, or drill into any one direct report. Same due-date pills, filters, and layout you already know. For example: "show my whole team's overdue work", or "just what one person has due this week".

![My Deadlines with the view picker open between the Filter and Preset buttons, showing your own name first, then My Team (incl. me), then individual direct reports](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000015eFkv&d=%2Fa%2FN300000OQjlF%2FjVdLdYLoIjiiXJ6DrI6zIDKfgN6Kmg13gjL3BE4.qps&asPdf=false)

## What's new

- **View picker in the header.** Managers get a picker beside the **Filter** and **Preset** buttons. It opens on **your own name**, so nothing changes until you deliberately widen the scope.
- **See your whole team.** Choose **My Team (incl. me)** to combine your own tasks with everyone who shares a Klient team with you.
- **Drill into one person.** Select any direct report to see just their **Overdue**, **Today**, **This Week**, **Next Week**, **Later**, and **No Due Date** buckets.
- **The same familiar view.** The manager view reuses the same due-date pills, project grouping, and filters as your own deadlines — nothing new to learn.
- **Only the options that apply to you.My Team (incl. me)** appears only when you actually share a team with someone else. If there is nothing to switch between, no picker appears at all.
- **Scoped safely.** Non-managers never see the picker and only see their own tasks; managers can only view the people they actually manage.
- **Your selection is remembered.** The person or team you were viewing is saved with your My Deadlines view and restored when you return.

## Your own work, your team, or one person

- **Your own name** — the default, and the first option in the list. Just your own deadlines, exactly as before.
- **My Team (incl. me)** — everyone who shares a team with you, plus your own tasks, combined into one list. Offered only when you share a team with at least one other resource.
- **An individual name** — one of your direct reports; the list narrows to just that person's deadlines.

Team membership follows your existing Klient teams, and direct reports come from the standard **Manager** field on the User record (active users only).

![A User record in Setup with the Manager field populated, which determines a person's direct reports](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000015QfnK&d=%2Fa%2FN300000OIn66%2FuTMDL94o3EX1YDzlbsfo1lD8CdOc5Sp1vEhkNahuRGY&asPdf=false)

## Turning it on (admins)

Manager View is **off by default** and is controlled by a new setting:

- **Setting:** Enable My Deadline Manager View (`Krow__Krow_User_Configuration__c.Krow__Enable_My_Deadline_Manager_View__c`)
- **Location:** Setup → Custom Settings → Klient User Configuration → Manage
- **Scope:** It's a hierarchy setting — set it at the **Org Default** to enable it org-wide, or at a Profile or User level to scope who gets it.
- **Effect:** When enabled, any user who has direct reports (via the User Manager field) gets the picker. Users with no direct reports are unaffected and see only their own deadlines.

![The Enable My Deadline Manager View checkbox enabled in the Klient User Configuration custom setting in Setup](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000015QSYM&d=%2Fa%2FN300000OInR3%2FnQHAcdKo1sOF_mDM.GNFOvK.d6pwgcYnXnOoh5Q_hw4&asPdf=false)

## How to use it

1. (Admin) Enable **Enable My Deadline Manager View** in Klient User Configuration.
2. Open **My Deadlines**. If you manage people, the view picker appears in the header, between **Filter** and **Preset**.
3. The picker opens on your own name. Click it and choose **My Team (incl. me)** or a specific direct report.
4. Use the due-date pills and filters exactly as you do for your own deadlines.

## Good to know

- **Your own deadlines are the default.** My Deadlines always opens on your own work — seeing a wider scope is always a deliberate choice.
- **Nothing changes for non-managers.** If you don't have direct reports, there's no picker and your view is exactly as before.
- **You only see who you manage.** The picker lists only you and your direct reports, and a manager can only open deadlines for those people.
- **No team, no team option.** If you don't share a Klient team with anyone, **My Team (incl. me)** isn't offered — the picker simply lists you and your direct reports.
- **Completed projects are excluded** from the team view, so the list stays focused on active work.
- **"No Due Date" is creator-based.** The dated buckets show tasks *assigned to* the person you're viewing, while the **No Due Date** bucket shows tasks that person *created* — by design.
- **Your selection sticks** with your saved My Deadlines view; if a saved person is no longer available, it falls back to **your own deadlines**.

**🚨 Upgrade Considerations**

Manager View is **off by default**. Upgrading changes nothing for existing users and **no action is required** — the view picker only appears once an administrator enables it, and only for users who have direct reports.

To turn it on, set **Enable My Deadline Manager View** in **Setup > Custom Settings > Klient User Configuration**. It is a hierarchy setting, so it can be enabled org-wide at the Org Default or scoped to specific Profiles or Users. No data migration is required.

**Learn more:** [My Deadlines - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AB8fKAG)

*Release 51.11*
