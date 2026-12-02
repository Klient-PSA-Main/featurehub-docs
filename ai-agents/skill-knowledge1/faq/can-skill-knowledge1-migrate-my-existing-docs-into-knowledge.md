---
title: "Can SKILL Knowledge1 migrate my existing docs into Knowledge?"
type: "FAQ"
feature: "SKILL Knowledge1"
category: "AI Agents"
published: "2026-06-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZFpKAO"
keywords: "Klient Knowledge skill, bulk import, migration, HTML Markdown to KAV, idempotent resumable, slug, mass import"
---

# Can SKILL Knowledge1 migrate my existing docs into Knowledge?

> Yes — an idempotent, resumable bulk-import playbook turns HTML/Markdown docs into Knowledge Articles, Draft-first with a gated publish.

*FAQ · [SKILL Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZFpKAO)*

---

## Question

Can SKILL Knowledge1 migrate my existing docs into Knowledge?

## Answer

Yes. Bringing a batch of existing content — a folder of HTML or Markdown files, an export, or a set of wiki pages — into Lightning Knowledge is a distinct job the skill handles with a repeatable bulk-import playbook. It builds a work-list from your source, derives a stable, URL-safe slug for each item, normalises each body to clean Knowledge-friendly HTML (converting Markdown first, stripping scripts and document wrappers, and uploading images so they link rather than inline), and then imports each item idempotently: it checks the current state first, so a re-run never double-creates an article or trips the one-draft-per-article rule. That makes the whole migration resumable — you can stop and re-run, and each item picks up where it left off. By default it imports as Drafts for your review and confirms with you before any bulk publish, since publishing exposes the whole batch at once.

Question: Can SKILL Knowledge1 migrate my existing docs into Knowledge? Answer: Yes. Bringing a batch of existing content — a folder of HTML or Markdown files, an export, or a set of wiki pages — into Lightning Knowledge is a distinct job the skill handles with a repeatable bulk-import playbook. It builds a work-list from your source, derives a stable, URL-safe slug for each item, normalises each body to clean Knowledge-friendly HTML (converting Markdown first, stripping scripts and document wrappers, and uploading images so they link rather than inline), and then imports each item idempotently: it checks the current state first, so a re-run never double-creates an article or trips the one-draft-per-article rule. That makes the whole migration resumable — you can stop and re-run, and each item picks up where it left off. By default it imports as Drafts for your review and confirms with you before any bulk publish, since publishing exposes the whole batch at once.
