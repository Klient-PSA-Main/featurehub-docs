---
title: "What should I do with my data if my company stops using Klient PSA?"
type: "FAQ"
feature: "Data Export"
category: "Klient PSA Basics"
published: "2026-11-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dtMP0AY"
keywords: ""
---

# What should I do with my data if my company stops using Klient PSA?

> How to back up every Klient PSA record before your licences end, remove your own dependencies on Klient objects, and uninstall the package without losing data.

*FAQ · [Data Export](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dtMP0AY)*

---

## Question

What should I do with my data if my company stops using Klient PSA?

## Answer

Klient PSA keeps your data in your own Salesforce org, in objects prefixed **Krow__** (projects, tasks, assignments, timesheets, resources, invoices and so on). Uninstalling the package permanently deletes those objects and their records, so back everything up first. Follow these steps in order.

**1. Export before your licences expire**
When your Klient PSA licences end, your users lose access to Klient objects. Run the export while the licences are still active.

- **Full backup:** in **Setup > Data Export**, click **Export Now**. Tick **Include all data** and **Include images, documents and attachments**. Salesforce emails you a link to a zip file with one CSV per object, including every Krow__ object.
- **Selected objects or fields:** use Data Loader if you only need specific data for your migration mapping.

**2. Point your own setup away from Klient**
Remove or repoint anything in your org that references Klient objects: lookup fields, flows, Apex, reports, dashboards, and custom fields you added to Klient objects. Fields you added to Krow__ objects are deleted along with the package. If you try to uninstall, Salesforce lists the remaining blockers.

**3. Check your new setup against the export**
Before you uninstall, confirm that record counts and key fields in your new setup match the exported CSVs.

**4. Uninstall last**
In **Setup > Installed Packages**, click **Uninstall** next to Klient PSA. Tick the option to save a copy of the package's data. This is a second backup, and Salesforce only keeps it for 48 hours, so download it straight away.

**Good to know**

- Salesforce limits how often you can use Export Now (for example, once every 7 days on Enterprise Edition), so plan the export ahead of your end date.
- Exported CSVs hold record IDs, not names, for lookups. Keep the parent objects (Projects, Resources) so you can rebuild the relationships.
- If only one person is leaving, not your whole company, see [Klient PSA User Deactivation — Step-by-Step Checklist](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AtJNKA0).

Klient PSA keeps your data in your own Salesforce org, in objects prefixed **Krow__** (projects, tasks, assignments, timesheets, resources, invoices and so on). Uninstalling the package permanently deletes those objects and their records, so back everything up first. Follow these steps in order.

## 1. Export before your licences expire

When your Klient PSA licences end, your users lose access to Klient objects. Run the export while the licences are still active.

- **Full backup:** in **Setup > Data Export**, click **Export Now**. Tick **Include all data** and **Include images, documents and attachments**. Salesforce emails you a link to a zip file with one CSV per object, including every Krow__ object.
- **Selected objects or fields:** use Data Loader if you only need specific data for your migration mapping.

## 2. Point your own setup away from Klient

Remove or repoint anything in your org that references Klient objects: lookup fields, flows, Apex, reports, dashboards, and custom fields you added to Klient objects. Fields you added to Krow__ objects are deleted along with the package. If you try to uninstall, Salesforce lists the remaining blockers.

## 3. Check your new setup against the export

Before you uninstall, confirm that record counts and key fields in your new setup match the exported CSVs.

## 4. Uninstall last

In **Setup > Installed Packages**, click **Uninstall** next to Klient PSA. Tick the option to save a copy of the package's data. This is a second backup, and Salesforce only keeps it for 48 hours, so download it straight away.

## Good to know

- Salesforce limits how often you can use Export Now (for example, once every 7 days on Enterprise Edition), so plan the export ahead of your end date.
- Exported CSVs hold record IDs, not names, for lookups. Keep the parent objects (Projects, Resources) so you can rebuild the relationships.
- If only one person is leaving, not your whole company, see [Klient PSA User Deactivation — Step-by-Step Checklist](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AtJNKA0).
