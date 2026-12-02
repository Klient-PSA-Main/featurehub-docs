---
title: "What do I need installed to use SKILL Assignment 1?"
type: "FAQ"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-10-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFQLKA4"
keywords: ""
---

# What do I need installed to use SKILL Assignment 1?

> The Klient MCP Data 1 server, version 1.2.0 or later. The skill is a playbook and does nothing without it.

*FAQ · [SKILL Assignment1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFQLKA4)*

---

**Question:** What do I need installed to use SKILL Assignment 1?

**Answer:** The **Klient MCP Data 1** server, at **version 1.2.0 or later**. The skill is a playbook, not a program — it holds no credentials and performs no Salesforce operation by itself; the server does the work as your signed-in Salesforce user. Version 1.2.0 is a hard requirement rather than a recommendation: earlier servers cannot set a resource's Project Role or create a Work Schedule, and staffing a new person fails without both. You also need the Klient PSA managed package in your org, and ordinary create/edit rights on resources, assignments and schedules — no delete permission is needed.
