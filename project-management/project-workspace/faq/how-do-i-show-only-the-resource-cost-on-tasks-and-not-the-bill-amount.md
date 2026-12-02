---
title: "How do I show only the resource cost on tasks, and not the bill amount?"
type: "FAQ"
feature: "Project Workspace"
category: "Project Management"
published: "2026-11-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000e8QH0AY"
keywords: ""
---

# How do I show only the resource cost on tasks, and not the bill amount?

> Choose the task columns and side-panel fields yourself: the Grid Columns and Task Detail field sets of Klient Task control which cost and bill fields show.

*FAQ · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000e8QH0AY)*

---

## Question

How do I show only the resource cost on tasks, and not the bill amount?

## Answer

Choose which fields show on tasks. Cost and bill amounts are ordinary Klient Task fields, so you show the cost fields and leave the bill fields out.

**In the Workspace grid** (per user): right-click a column name, go to **Show columns**, and untick the bill fields you don't want to see.

**For everyone** (administrator): edit the Klient Task field sets.

- **Grid Columns** controls the columns available in the Workspace Grid View. Keep the cost fields and remove the bill fields.
- **Task Detail** controls the fields on the Details tab of the Task Side Panel. Remove the bill fields there too.

A field you remove from a field set is only hidden from that view. Its value is still calculated, and anyone with access to the field can still see it on the record or in reports. To hide a field from some people everywhere, remove their read access to it with field-level security.

See [How can I add or remove fields in the Workspace?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-I-add-or-remove-fields-in-the-Workspace) and [Edit a Klient Object Field Set](https://krowsoftware.my.site.com/customer/s/article/Edit-a-Klient-Object-Field-Set).
