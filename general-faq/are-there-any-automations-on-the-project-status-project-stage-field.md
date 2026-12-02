---
title: "Are there any automations on the Project Status (project stage) field?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dODl0AM"
keywords: "project stage automation, project status automation, what happens when project status changes, project stage field, complete project automatically, auto archive project, disable auto archive, project status change timeline, project status workflow, project stage trigger"
---

# Are there any automations on the Project Status (project stage) field?

> Yes. Setting Project Status to Complete completes and archives the project, and every status change can be logged on the Project Timeline and synced to Sage Intacct.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dODl0AM)*

---

## Question

Are there any automations on the Project Status (project stage) field? What happens when I change a project's stage?

## Answer

Yes. Project Status (`Krow__Project_Status__c`) is the project's stage: Not Started, Pipeline, In Progress, At Risk, Complete or Canceled. Klient PSA acts on it in these cases:

- **Status set to Complete:** % Complete is set to 100, Completion Date is set to today, and Archived is ticked, unless **Disable Auto Archive** is ticked in Klient Configuration. Moving the project back to another status does not untick Archived.
- **% Complete reaches 100:** Project Status is set to Complete, with the same Completion Date and Archived updates. This works with every Completion % Method.
- **Project Timeline:** when **Activate Timeline** is ticked in Klient Configuration, every status change adds a "Project Status Change" entry to the project's timeline, with the old and the new value.
- **Sage Intacct:** when project sync to Sage Intacct is on, a status change on a project already sent to Intacct ticks Update Accounting System Data, so the next scheduled sync sends the new status.

Klient PSA changes no other project field when the status moves between the other values. Your org can also have its own Flows on this field: check Setup > Flows if a status change does something not listed here.

Full field reference: [Klient Project](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-project-object-reference).

Yes. Project Status (`Krow__Project_Status__c`) is the project's stage: Not Started, Pipeline, In Progress, At Risk, Complete or Canceled. Klient PSA acts on it in these cases:

- **Status set to Complete:** % Complete is set to 100, Completion Date is set to today, and Archived is ticked, unless **Disable Auto Archive** is ticked in Klient Configuration. Moving the project back to another status does not untick Archived.
- **% Complete reaches 100:** Project Status is set to Complete, with the same Completion Date and Archived updates. This works with every Completion % Method.
- **Project Timeline:** when **Activate Timeline** is ticked in Klient Configuration, every status change adds a "Project Status Change" entry to the project's timeline, with the old and the new value.
- **Sage Intacct:** when project sync to Sage Intacct is on, a status change on a project already sent to Intacct ticks Update Accounting System Data, so the next scheduled sync sends the new status.

Klient PSA changes no other project field when the status moves between the other values. Your org can also have its own Flows on this field: check Setup > Flows if a status change does something not listed here.

Full field reference: [Klient Project](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-project-object-reference).
