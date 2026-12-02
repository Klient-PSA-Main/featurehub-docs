---
title: "STAFFY1 0.6.0.1 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ev9F0AQ"
keywords: ""
---

# STAFFY1 0.6.0.1 — Release Summary

> Run STAFFY1 on the new Agentforce Builder, with scheduling, approval and security fixes — see what's new in STAFFY1 0.6.0.1.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ev9F0AQ)*

---

## STAFFY1 0.6.0.1

STAFFY1 now runs on the new Agentforce Builder, from one agent script you load into your STAFFY1 agent, with scheduling, approval and security fixes.

## What's New

### 🔥 Spotlight

#### [STAFFY1: New Agentforce Builder](https://krowsoftware.my.site.com/featurehub/article?urlName=staffy1-new-agentforce-builder-release-notes-0-6-0)

STAFFY1 is now an Agentforce Employee Agent built from an agent script, the way TIMEY1 and SCOPEY1 are. The script replaces the agent template and its 14 topics: the topics are now 14 subagents with the same names, backed by the same 30 actions. You download the script from the Klient Feature Hub and paste it into Agentforce Builder, or deploy it with the Salesforce CLI. Upgrades work the same way: load the new version's script, commit and activate it. The chat component still calls the agent STAFFY1, so pages that already show STAFFY need no change.

### Fixes

#### [STAFFY1: Scheduling and Approval Fixes](https://krowsoftware.my.site.com/featurehub/article?urlName=staffy1-scheduling-and-approval-fixes-release-notes-0-6-0)

A total booked for someone new on a task saves exactly that total, "next 2 weeks" starts today, and approving with nothing to approve gets a plain reply.

#### [STAFFY1: Security Fixes](https://krowsoftware.my.site.com/featurehub/article?urlName=staffy1-security-fixes-release-notes-0-6-0)

Replies name only records the user can see, booking a resource onto a task needs edit access to it, and record names show as plain text in the chat.

## About this release

STAFFY1 0.6.0.1 was released on November 23, 2026 and requires Klient PSA 51.11 or above. It moves STAFFY1 to the new Agentforce Builder and fixes scheduling, approval and security issues found since the first release. After upgrading, load the new agent script and assign the agent's permission sets. The cheat sheet below lists every step.

## Upgrade Cheat Sheet

| AI Agents |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 STAFFY1: New Agentforce Builder** — one agent script replaces the agent template and its 14 topics. | Confirm Klient PSA is **51.11 or above** under **Setup → Installed Packages**, and that **Einstein Bots** is on under **Setup → Einstein Bots**. Download the 0.6.0.1 script from [STAFFY1 Agent Script Files](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000esuX0AQ) and load it into your STAFFY1 agent, then commit a new version and activate it. On 0.3.0.1 or earlier, load it with the Salesforce CLI so it becomes a new version of your existing agent; do not create a second one. Wait about 3 minutes and send one test message. Give every STAFFY1 user the agent's generated STAFFY1 permission set and **Access Agentforce Default Agent**, alongside **STAFFY1 Agent Access**. Removing and re-adding topics after an upgrade no longer applies. Every step is in the [STAFFY1 Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2bBKAS). |
