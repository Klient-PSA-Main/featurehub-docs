---
title: "Why are a resource’s actual hours missing from the Resource Planner even though their timesheets are approved?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czIb0AI"
keywords: "actual hours not showing resource planner, approved timesheets not on planner, actual hrs missing, display actual hours one resource, role mismatch timesheet split, project role vs project assignment role, logged hours not on project assignment row, actuals missing planner"
---

# Why are a resource’s actual hours missing from the Resource Planner even though their timesheets are approved?

> The Resource Planner shows a resource’s actual hours on a Project Assignment row only when the time was logged on the same project under the same role as that assignment.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czIb0AI)*

---

## Question

Why are a resource’s actual hours missing from the Resource Planner even though their timesheets are approved?

## Answer

The Resource Planner shows a resource’s actual hours on a Project Assignment row only when the time was logged on the same project under the same role as that assignment.

With **Actual Hrs** turned on (**Display Actual Hours** in the settings menu), the planner reads the resource’s Timesheet Splits and adds them to the row whose project matches the split’s **Klient Project** and whose **Role** (Krow__Role__c) matches the split’s **Project Role** (Krow__Project_Role__c). Time logged under a role that has no matching Project Assignment on that project is not shown on any row. Approval status is not checked. Two exceptions: splits with no role appear on the resource’s first role-based assignment on that project, and an assignment with no role picks up splits logged under the resource’s default Project Role.

To fix it, compare the Project Role on the resource’s Timesheet Splits for the project with the Role on their Project Assignment, then make them agree: change the Role on the Project Assignment, or correct the role on the time entries.

Changing a Project Assignment’s Role also makes Klient PSA update, in a background job, the Project Role on the timesheet details linked to that assignment and their splits, including approved and invoiced time. Rates on approved or invoiced time are not recalculated, so check bill rates before invoicing.

For example, Sam’s Project Assignment on Grant Writing has the Role Specialist, but his approved time was logged as Writer, so his actual hours don’t appear. Once the assignment and the splits use the same role, they do.

Question: Why are a resource’s actual hours missing from the Resource Planner even though their timesheets are approved? Answer:

The Resource Planner shows a resource’s actual hours on a Project Assignment row only when the time was logged on the same project under the same role as that assignment.

With **Actual Hrs** turned on (**Display Actual Hours** in the settings menu), the planner reads the resource’s Timesheet Splits and adds them to the row whose project matches the split’s **Klient Project** and whose **Role** (Krow__Role__c) matches the split’s **Project Role** (Krow__Project_Role__c). Time logged under a role that has no matching Project Assignment on that project is not shown on any row. Approval status is not checked. Two exceptions: splits with no role appear on the resource’s first role-based assignment on that project, and an assignment with no role picks up splits logged under the resource’s default Project Role.

To fix it, compare the Project Role on the resource’s Timesheet Splits for the project with the Role on their Project Assignment, then make them agree: change the Role on the Project Assignment, or correct the role on the time entries.

Changing a Project Assignment’s Role also makes Klient PSA update, in a background job, the Project Role on the timesheet details linked to that assignment and their splits, including approved and invoiced time. Rates on approved or invoiced time are not recalculated, so check bill rates before invoicing.

For example, Sam’s Project Assignment on Grant Writing has the Role Specialist, but his approved time was logged as Writer, so his actual hours don’t appear. Once the assignment and the splits use the same role, they do.
