---
title: "How can I change the order of tasks in the Task Checklist?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIZFCA4"
keywords: "reorder checklist items, change order task checklist, rearrange checklist, drag drop checklist, sort checklist tasks, clonedcreateddate, checklist order, move checklist items, reorder subtasks checklist, checklist sequence"
---

# How can I change the order of tasks in the Task Checklist?

> By default it orders them by CreatedDate on the Task Checklist records 1. In the side Task panel checklist tab, drag and drop the checklist items within a group to rearrange tasks. ![2024-07-30_17-30-10 (1).gif](https://

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIZFCA4)*

---

## Question

Are you able to move / change the order around of the tasks around in the Task Checklist.

Can I for example re-order the tasks after I've entered them?

## Answer

By default it orders them by CreatedDate on the Task Checklist records

1. In the side Task panel checklist tab, drag and drop the checklist items within a group to rearrange tasks.

![2024-07-30_17-30-10 (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMCF&feoid=00N1P00000A2Sfm&refid=0EMN300000BD1Uc)

1. It can also be sorted by ClonedCreatedDate.

As per the following query ORDER BY ClonedCreatedDate__c NULLS LAST,createddate

Solution:

1. Go to Setup->Object Manager->Task Checklist->Page Layout
2. Add the ClonedCreatedData field to your page layout
3. Go to your desired Task record and under its related lists you should have Task Checklists
4. Open the Task Checklist records and set their ClonedCreatedData with different time values in the desired chronological order.

Alternatively, you can create a Task Checklist tab and then create a listview filter on specific tasks to be able to view and edit ClonedCreatedData from that listview. Note that ClonedCreatedData needs to be on the page layout for it to be editable from the listview.
