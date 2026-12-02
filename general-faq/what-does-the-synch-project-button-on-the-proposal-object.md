---
title: "What does the Synch Project button on the Proposal object?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000001XA1KAM"
keywords: "sync project button on proposal, synch project proposal fields, proposal to project field mapping, update project from proposal, proposal line to project assignment, sync bill rate cost rate hours role, proposal sync deletes assignments, align project with proposal"
---

# What does the Synch Project button on the Proposal object?

> **Sync Project** button does the below updates fields on the associated project and related project assignments: **Klient Project Object <= Proposal Object** Field of project <= Field of proposal Project's Project start 

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000001XA1KAM)*

---

## Question

What does the **Synch Project** button on the Proposal object?

## Answer

**Sync Project** button does the below updates fields on the associated project and related project assignments:

**Klient Project Object <= Proposal Object**

Field of project <= Field of proposal

Project's Project start date <= Proposal's Start Date

Project's Project end date <= Proposal's End Date

Project's Project Billing Type <= Proposal's Billing Type

Project's Include in Rev Rec <= Proposal's "Include in Rev Rec"

Project's Budgeted Cost <= Proposal's Budgeted Cost

Project's Expected Revenue <= Proposal's Expected Revenue

**Project Assignment Object <= Proposal Line Object** (By matching Project resource and role assigned on Project assignment and Proposal Line)

Project Assignment's Bill Rate <= Proposal Line's Sales Price / Bill Rate

Project Assignment's Cost Rate <= Proposal Line's Cost Rate

Project Assignment's Project Hours <= Proposal Line's Hours

Project Assignment's Role <= Proposal Line's Role

**If the Proposal has extra proposal lines related to a resource that is not assigned on the project then it creates a new project assignment for the resource on the project with the below mapping :**

Project Assignment's Project Resource <= Proposal Line's Project Resource

Project Assignment's Bill Rate <= Proposal Line's Sales Price / Bill Rate

Project Assignment's Cost Rate <= Proposal Line's Cost Rate

Project Assignment's Project Hours <= Proposal Line's Hours

Project Assignment's Role <= Proposal Line's Role

Project Assignment's Status <= Klient Configuration's Default Project Assignment Status

If the Project has extra project assignments that do not have a matching proposal line then those extra project assignments will get deleted. Ultimately, the Project Assignments will be aligned with the Proposal Lines.
