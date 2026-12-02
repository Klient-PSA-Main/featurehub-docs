---
title: "TIMEY1 - Why do TIMEY1 drafts never confirm?"
type: "FAQ"
feature: ""
category: ""
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJAbKAO"
keywords: ""
---

# TIMEY1 - Why do TIMEY1 drafts never confirm?

> Almost always the TimeyCache Platform Cache partition sitting at 0 MB — a managed package install never carries the allocation across, and an administrator has to allocate at least 1 MB by hand.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJAbKAO)*

---

The usual cause is that the `TimeyCache` Platform Cache partition has no capacity allocated in your org. It is an administrator fix and takes a minute.

**A managed package install does not carry the allocation across.** The partition arrives in your org at **0 MB** — the partition metadata installs, with both its Organization and Session rows, but the capacity behind it does not. It has to be allocated by hand on every install.

With 0 MB allocated the failure is silent rather than loud: writes appear to succeed and do nothing, reads come back empty, and there is no error to catch and nothing in the logs. What users report is drafts that will not confirm, which does not look like a cache problem at all.

To fix it:

- Confirm the org has at least **1 MB of Organization cache still free**. If every megabyte is already committed to other partitions, free some first — there is nothing to give TIMEY1 otherwise.
- Go to **Setup > Platform Cache**, open `TimeyCache`, and allocate at least **1 MB** of org cache.

An empty Setup Audit Trail is not evidence either way — Salesforce does not log Platform Cache changes at all. Read the capacity on the partition itself.

With the cache allocated, a draft is kept for 30 minutes after its last change; after that TIMEY1 says it has expired and you run it again.

The pending draft is not the only thing held there. The partition also holds delete confirmations, a saved row you asked to move or remove while it waits for your yes, your last row change so that **undo** can put it back, the week TIMEY1 has just shown you, meetings waiting for you to say where they go, a "last week" or "next week" you named, and the row TIMEY1 has just found for you. With 0 MB allocated a delete keeps asking for confirmation and never goes through. Learned calendar mappings and async save-job progress are stored durably on user preference records, and personal rules in each user's own preferences file, so they are unaffected.
