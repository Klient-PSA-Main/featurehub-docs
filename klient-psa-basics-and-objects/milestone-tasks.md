---
title: "Milestone Tasks"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL7pCAG"
keywords: "milestones, milestone billing, fixed fee milestone, milestone payment, key project events, invoice on milestone, deliverable payment, phase completion charge, milestone diamond, project checkpoints, bill at milestone, milestone invoicing"
---

# Milestone Tasks

> Use Milestone Tasks to define key event within your Klient Project.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL7pCAG)*

---

##### Table Of Contents

- [Overview](#CPZACAkbiiM)
- [Prerequisites](#CPZACAfnEbz)

  - [Required Version](#CPZACAgacH2)
  - [User Permissions](#CPZACARw4md)

- [Create a Milestone Task](#CPZACA715wI)

  - [Milestone Payments](#CPZACA6VAIm)

- [Related Articles](#CPZACAJeIds)

---

# Milestone Tasks

# Overview

**Milestones** are a special type of Klient Task used to pinpoint an occurrence in a project schedule such as the start or completion of a major phase of work, an important event, or the delivery of a key document.

In Klient, you can attach a fee to Milestones Tasks, which will be invoiced to the customer upon completion of the Milestone.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

Milestone Tasks are accessible to all Klient Permission Set Groups.

# Create a Milestone Task

You can create a Milestone Task the same way you create any other Klient Task. Once it is created, simply check the **Milestone?** field of the Klient Task to turn it into a Milestone Task.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgWps&d=%2Fa%2F4z000000UuTf%2FAntoIFQEM_i2kZrijpdk0Gv30R54.ppf8c0U87vhj1w&asPdf=false)

​

Milestones typically have a zero-day **Duration **(Start Date and Due Date are the same) and display as a diamond icon on the Workspace Timeline view:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgWpx&d=%2Fa%2F4z000000UuTk%2FVG0Tz_viLZmhMpc.nfAKZT_hF5f6d01ApMGUMzfOeJI&asPdf=false)

##
Milestone Payments

A **Milestone Payment** represents a unique charge that must be payed once a specific Milestone is reached. In Klient, you can add such a charge to a Milestone Task by indicating the amount in the **Milestone Payment** field of the desired Klient Task.

On the Workspace Timeline, Milestones with a specified Milestone Payment amount are indicated with a **black diamond**, while Milestones without a payment are represented with a **purple diamond**.

When a Milestone task is marked as Completed, the amount from the Milestone Payment field becomes available for invoicing. Each completed Milestones with a Milestone Payment is added to the relevant Invoice as a separate **Invoice Fixed-Fee Items** whose Description field is populated with the Task Name of the Milestone task.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgWq7&d=%2Fa%2F4z000000UuTp%2FkY7dOIXApdJzY4A3RooVT3MnHaujFD7xQ4XlwbX8xRA&asPdf=false)

#
Related Articles

[Klient Task - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Task-Object)
[Invoice - Object](https://krowsoftware.my.site.com/customer/s/article/Invoice-Object)
[Invoice Fixed-Fee Item - Object](https://krowsoftware.my.site.com/customer/s/article/Invoice-Fixed-Fee-Item)

​

​
