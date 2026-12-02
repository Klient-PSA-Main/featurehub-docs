---
title: "What do I need installed to use SKILL Touchpoint 1?"
type: "FAQ"
feature: "SKILL Touchpoint1"
category: "AI Agents"
published: "2026-10-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFbdKAG"
keywords: ""
---

# What do I need installed to use SKILL Touchpoint 1?

> The Klient MCP Data 1 server, 1.2.0 or later recommended. Gmail and Google Calendar connectors are optional and add sending and invite reading.

*FAQ · [SKILL Touchpoint1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFbdKAG)*

---

**Question:** What do I need installed to use SKILL Touchpoint 1?

**Answer:** The **Klient MCP Data 1** server — the skill is a playbook and cannot read or write anything in Klient without it. Version **1.2.0 or later** is recommended: earlier servers could resolve a task named in an action item to the wrong record, which matters because this skill matches action items to tasks by name. Two things are optional. Your AI client's **Gmail and Google Calendar connectors**, if connected, let it send the follow-up and read a meeting's attendees; without them it drafts and you send. And `KLIENT_MCP_EXTRA_READABLE=Case` on the server enables the Case Insights block in meeting prep.
