---
title: "STAFFY1 - Security Fixes - Release Notes - 0.6.0"
type: "Release Notes"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ev7d0AA"
keywords: ""
---

# STAFFY1 - Security Fixes - Release Notes - 0.6.0

> STAFFY1 now respects each user's record access, and shows record names as plain text in the chat.

*Release Notes · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ev7d0AA)*

---

Release 0.6.0 — Fix

# STAFFY1: Security Fixes

STAFFY1 now respects each user's record access, and shows record names as plain text in the chat.

- **Records:** before, replies could name projects, tasks and resources the user could not open; now they name only records the user can see.
- **Bookings:** before, a user who could only read a task could still book a resource onto it; now booking needs edit access to the task.
- **Chat:** before, HTML in a record name could run as code; now it shows as text, and links open only Salesforce or web pages.

*Release 0.6.0*
