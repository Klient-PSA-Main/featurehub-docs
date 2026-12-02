---
title: "Why does SKILL Assignment 1 ask for a role and a work schedule?"
type: "FAQ"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFVBKA4"
keywords: ""
---

# Why does SKILL Assignment 1 ask for a role and a work schedule?

> Klient requires both. A resource with no Project Role cannot be assigned to anything, and hours cannot be booked without a Work Schedule.

*FAQ · [SKILL Assignment1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFVBKA4)*

---

**Question:** Why does SKILL Assignment 1 ask for a role and a work schedule?

**Answer:** Because Klient requires both, and a new resource has neither. A Project Resource with no **Project Role** cannot be assigned to anything — Klient refuses with "A role is required for each project assignment resource." And Klient cannot build a booking without a **Work Schedule**, the record holding the person's standard week; without one you get "Task assignment schedule cannot be created due to the project resource not having a work schedule set up." The skill clears both as part of the flow. It asks what the person's week actually is rather than assuming nine to five, because part-time, compressed and four-day weeks are common — and every booking you make afterwards is shaped from that record.
