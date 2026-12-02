# Jira Sync

**Category:** Jira · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Jira%20Sync)

> Klient Jira Sync delivers bidirectional integration between Salesforce-native Klient PSA and Atlassian Jira Cloud via REST API. No double entry.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [eLearning](#elearning) | 1 |
| [Feature Reference](#feature-reference) | 2 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 14 |
| [FAQ](#faq) | 19 |

## Feature Spotlight

- [Jira Sync - Feature Spotlight](feature-spotlight.md) — Klient Jira Sync delivers bidirectional integration between Salesforce-native Klient PSA and Atlassian Jira Cloud via REST API. No double entry.

## Quick Start Guide

- [Jira Sync - Quick Start Guide](quick-start.md) — Get started with Klient Jira Sync in six tasks: open the Klient Jira Sync tab, import a Jira project or one of its Epics into Klient PSA, sync its tasks, and tu

## eLearning

- [Jira Sync - eLearning](elearning.md) — Interactive course on Jira Sync: the three directions of flow, bringing Jira projects and issues in, linking a Klient project to a single Jira work item such as

## Feature Reference

- [Jira Sync - Feature Reference](feature-reference/jira-sync-feature-reference.md) — Comprehensive reference for Klient Jira Sync: bidirectional Salesforce-Jira project, work item, task, field, comment, and user synchronization for Klient PSA.
- [Jira Sync - Selected Work Items - Feature Reference](feature-reference/jira-sync-selected-work-items-feature-reference.md) — Reference for Selected Work Items in Klient Jira Sync: a Klient project that holds only the Jira work items picked by hand, from any Jira space.

## Admin Guide

- [Jira Sync - Admin Guide](admin-guide.md) — Step-by-step admin setup for Klient Jira Sync: JIRA_API Named Credential, the Klient Jira Sync and Klient Jira Sync Admin permission sets, custom settings, the 

## Release Notes

- [Jira Sync - Three Tabs on the Jira Sync Page - Release Notes - 1.9](release-notes/jira-sync-three-tabs-on-the-jira-sync-page-release-notes-1-9.md) — The Klient Jira Sync page is now arranged in three tabs: Full Sync, Selected Work Items and Scheduled Job. The schedule status and buttons are on the Scheduled 
- [Jira Sync - Task Summary Status, Last Synced and Broken Links - Release Notes - 1.9](release-notes/jira-sync-task-summary-status-last-synced-and-broken-links-release-not.md) — The Task Summary now shows each synced task's Klient status and when it was last checked against Jira, and it lists the Klient tasks whose link to Jira is broke
- [Jira Sync - Task Summary on Large Jira Projects Fix - Release Notes - 1.9](release-notes/jira-sync-task-summary-on-large-jira-projects-fix-release-notes-1-9.md) — The Task Summary now reads Jira projects of more than 10,000 issues to the end and opens long lists quickly.
- [Jira Sync - Selected Work Items - Release Notes - 1.9](release-notes/jira-sync-selected-work-items-release-notes-1-9.md) — You can now build a Klient project from only the Jira work items you pick, from any Jira space, instead of syncing a whole space or everything under one work it
- [Jira Sync - Search Since Date Fix - Release Notes - 1.9](release-notes/jira-sync-search-since-date-fix-release-notes-1-9.md) — Before, Search Since Date read only the first issues created since the date, so one busy Jira project could hide the others. Now it finds the oldest matching is
- [Jira Sync - Jira Sync Page Loading and Dates Fix - Release Notes - 1.9](release-notes/jira-sync-jira-sync-page-loading-and-dates-fix-release-notes-1-9.md) — The Klient Jira Sync page now keeps its results on screen while it loads, explains load errors and shows dates in your Salesforce time zone.
- [Jira Sync - Field Mappings per Jira Space - Release Notes - 1.9](release-notes/jira-sync-field-mappings-per-jira-space-release-notes-1-9.md) — A field mapping can now apply to specific Jira spaces only, so two spaces that use different statuses or picklist values for the same Jira field can each have t
- [Jira Sync - Assignee Not Set Message Fix - Release Notes - 1.9](release-notes/jira-sync-assignee-not-set-message-fix-release-notes-1-9.md) — Before, when Klient refused the Task Assignment of a task imported from Jira, for example because the assignee's Project Resource has no Project Role, the assig
- [Jira Sync - Task Sync Follows the Project's Jira Link and Your Access - Release Notes - 1.8](release-notes/jira-sync-task-sync-follows-the-project-s-jira-link-and-your-access-re.md) — Task syncs now always use the Jira project or work item stored on the Klient project, and they follow each user's Salesforce access: you see and push only the K
- [Jira Sync - Sync Overwrites and Re-Linking Fix - Release Notes - 1.6](release-notes/jira-sync-sync-overwrites-and-re-linking-fix-release-notes-1-6.md) — Syncing with Jira no longer overwrites data on either side, and a Klient project that is already linked can no longer be linked again.
- [Jira Sync - Project Delete and Permission Safeguards - Release Notes - 1.6](release-notes/jira-sync-project-delete-and-permission-safeguards-release-notes-1-6.md) — Before, deleting a linked Klient project also deleted its Jira project. Now that happens only when an admin turns it on, and Jira Sync actions follow each user'
- [Jira Sync - Link a Project to a Jira Work Item - Release Notes - 1.6](release-notes/jira-sync-link-a-project-to-a-jira-work-item-release-notes-1-6.md) — You can now link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project, so several Klient projects can share one Jira project
- [Jira Sync - Klient Jira Sync Tab and Project Auto-Sync - Release Notes - 1.6](release-notes/jira-sync-klient-jira-sync-tab-and-project-auto-sync-release-notes-1-6.md) — Before, admins built a Lightning page in App Builder to reach Jira Sync. Now the package installs a Klient Jira Sync tab, and the Task Summary has a Project Aut
- [Jira Sync - Release Notes - 1.5](release-notes/jira-sync-release-notes-1-5.md) — Jira Sync 1.5 adds configurable status and priority value mapping, a Project record Quick Action, UI-driven scheduling, and reliable multi-project auto-sync.

## FAQ

- [Can I link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project?](faq/can-i-link-a-klient-project-to-one-jira-work-item-such-as-an-epic-inst.md) — Yes. Link Jira Project can link a Klient project to one work item of any type except a sub-task, and task sync then imports only the items under it.
- [Can I schedule Auto-Sync without running Anonymous Apex?](faq/can-i-schedule-auto-sync-without-running-anonymous-apex.md) — Yes. On the Klient Jira Sync page, open the Scheduled Job tab and click Every 15 Minutes or Hourly; the buttons need the Klient Jira Sync Admin permission set o
- [Can I sync Klient custom fields to my own Jira custom fields?](faq/can-i-sync-klient-custom-fields-to-my-own-jira-custom-fields.md) — Yes. Create an Account Code Mapping record with your Jira field ID as Accounting System Field API Name and your Klient task field as Klient Field API Name.
- [Can I sync only some Jira work items into a Klient project?](faq/can-i-sync-only-some-jira-work-items-into-a-klient-project.md) — Yes, with Selected Work Items: pick the Jira work items by hand, from any Jira space, and only those are synced into the Klient project.
- [Does Klient Jira Sync work with Jira Server or Jira Data Center?](faq/does-klient-jira-sync-work-with-jira-server-or-jira-data-center.md) — No — Klient Jira Sync supports Jira Cloud only via REST API v3.
- [How are Klient users matched to Jira users for assignee sync?](faq/how-are-klient-users-matched-to-jira-users-for-assignee-sync.md) — Each Project Resource stores the person's Jira account ID in its Jira Username field, filled by the Match with Jira User action.
- [How do I pause auto-sync for one project without losing its task settings?](faq/how-do-i-pause-auto-sync-for-one-project-without-losing-its-task-setti.md) — Turn off Project Auto-Sync in the Task Summary; the scheduled sync skips the project and each task keeps its own Auto-Sync setting.
- [How do I set up Status and Priority sync?](faq/how-do-i-set-up-status-and-priority-sync.md) — Create one Account Code Mapping per field on the Jira status or priority field, with a Jira Picklist Value Mapping that translates the values.
- [How do I use a different field mapping for each Jira space?](faq/how-do-i-use-a-different-field-mapping-for-each-jira-space.md) — Enter the space keys in Jira Space Keys on each Account Code Mapping: TLE, REVQ limits it to those spaces, :TLE excludes TLE, blank applies to every space.
- [Is the Klient–Jira sync truly bidirectional, or does it only push one direction?](faq/is-the-klient-jira-sync-truly-bidirectional-or-does-it-only-push-one-d.md) — Yes: Jira work items come into Klient as tasks and Klient task changes go to Jira, with a few one-way parts such as Chatter comments and assignee.
- [What does Linked Tasks Missing in Jira mean in the Task Summary?](faq/what-does-linked-tasks-missing-in-jira-mean-in-the-task-summary.md) — It lists Klient tasks whose Jira link is broken: the issue was deleted or hidden, moved out of the linked Jira project or work item, or is linked from two Klien
- [Why can't I edit the Jira Base URL, the Jira delete settings or the Jira Picklist Value Mapping?](faq/why-can-t-i-edit-the-jira-base-url-the-jira-delete-settings-or-the-jir.md) — The Klient Jira Sync permission set makes these settings read-only; editing them needs Klient Jira Sync Admin or a System Administrator.
- [Why can't I see Every 15 Minutes, Hourly or Run Now in Scheduled Job Status?](faq/why-can-t-i-see-every-15-minutes-hourly-or-run-now-in-scheduled-job-st.md) — The schedule buttons need the Klient Jira Sync Admin permission set or Modify All Data; other users see the job status only.
- [Why didn't a task I created in Klient appear in Jira?](faq/why-didn-t-a-task-i-created-in-klient-appear-in-jira.md) — Klient creates the Jira issue only when Create Task In Jira is checked and the project is linked to a whole Jira project; the task's Sync Message says why not.
- [Why does the sync result say an assignee was not set?](faq/why-does-the-sync-result-say-an-assignee-was-not-set.md) — Klient refused the Task Assignment of an imported task, for example because the assignee's Project Resource has no Project Role. The task was still created.
- [Why wasn't a mapped field sent to Jira when I saved or pushed a task?](faq/why-wasn-t-a-mapped-field-sent-to-jira-when-i-saved-or-pushed-a-task.md) — Mapped Klient fields that the pushing user can't read are left out of a push to Jira; the rest of the task is still sent.
- [Will deleting a Klient project delete its Jira project?](faq/will-deleting-a-klient-project-delete-its-jira-project.md) — No, not by default: a Klient project delete reaches Jira only when Enable Jira Project Delete is checked, and never for a project linked to one work item.
- [Will deleting a task in Klient delete the linked issue in Jira?](faq/will-deleting-a-task-in-klient-delete-the-linked-issue-in-jira.md) — No, not by default: a Klient task delete reaches Jira only when Enable Jira Issue Delete is checked in Krow User Configuration.
- [What should I check after upgrading Klient Jira Sync from version 1.5?](faq/what-should-i-check-after-upgrading-klient-jira-sync-from-version-1-5.md) — Links, mappings and the auto-sync schedule carry over; check the tab, the Project layout fields, Enable Jira Project Delete and the two permission sets.
