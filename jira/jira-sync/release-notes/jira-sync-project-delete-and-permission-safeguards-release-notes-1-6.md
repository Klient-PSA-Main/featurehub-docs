---
title: "Jira Sync - Project Delete and Permission Safeguards - Release Notes - 1.6"
type: "Release Notes"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpdl0AA"
keywords: "Jira Sync, Enable Jira Project Delete, Jira project delete opt-in, Jira Sync permissions, sharing and field permissions, edit access Jira sync, Enable Jira Integration off, Krow User Configuration, Jira Sync 1.6"
---

# Jira Sync - Project Delete and Permission Safeguards - Release Notes - 1.6

> Before, deleting a linked Klient project also deleted its Jira project. Now that happens only when an admin turns it on, and Jira Sync actions follow each user's Salesforce sharing and field permissions.

*Release Notes · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpdl0AA)*

---

Release 1.6 — Update

# Jira Sync: Project Delete and Permission Safeguards

Before, deleting a linked Klient project also deleted its Jira project. Now that happens only when an admin turns it on, and Jira Sync actions follow each user's Salesforce sharing and field permissions.

- When **Enable Jira Project Delete** is on, deleting a Klient project deletes its linked Jira project and every issue in it.
- Linking, importing, the auto-sync toggles and a **Sync All Tasks** you start all use your own sharing, object and field permissions.
- While **Enable Jira Integration** is off, every Jira Sync action is refused and the scheduled auto-sync does nothing; you can still view or unschedule the job.

**Users will notice:** someone without edit access to a Klient project or task now gets an error when they link it, import into it or push it to Jira.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** to keep deleting the Jira project when its Klient project is deleted, check Enable Jira Project Delete in Setup → Custom Settings → Krow User Configuration → Manage (off by default).
- **Admin action:** give everyone who runs project or task syncs the Klient Jira Sync permission set and edit access to the Klient projects and tasks they sync.

*Learn more: [Jira Sync Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA)*

*Release 1.6 — Beta: October 8, 2026*
