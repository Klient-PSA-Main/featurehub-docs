---
title: "Why can't I change a Revenue Template?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBmL0AU"
keywords: "revenue template, in use, template locked, can't change revenue template, clone template, revenue templates, segment"
---

# Why can't I change a Revenue Template?

> A template used by a posted run is In Use: its method settings are locked and it can't be deleted. Clone it (the copy starts unlocked) and use the copy.

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBmL0AU)*

---

## Question

Why can't I change a Revenue Template?

## Answer

The template is **In Use**: a posted revenue recognition run used it, so how it recognizes revenue can't change.

- Locked fields: **Template Type**, **Revenue Source**, **Preset**, **Convention**, **Progress Measure**, **Cap** and **Recognize Unused at Expiry**. The name and owner stay editable.
- **In Use** is set automatically and nobody can clear it, admins included. This keeps posted revenue consistent with the rules that produced it.
- To use different settings, clone the template, change the copy, and choose the copy as the **Revenue Template** on the contract lines that need it. The copy starts unlocked, with **In Use** unticked.
- A template that is **In Use** can't be deleted: "This template is used by posted revenue, so it can't be deleted. Clone it to change how it recognizes revenue." A template that contract lines use can't be deleted either: "This template is used by N contract line(s). Give them another template first, then delete it."

Changing the template on a contract line that already has posted revenue starts a new segment: the amount recognized so far is kept and only the rest follows the new template.

**Question:** Why can't I change a Revenue Template?

**Answer:**

The template is **In Use**: a posted revenue recognition run used it, so how it recognizes revenue can't change.

- Locked fields: **Template Type**, **Revenue Source**, **Preset**, **Convention**, **Progress Measure**, **Cap** and **Recognize Unused at Expiry**. The name and owner stay editable.
- **In Use** is set automatically and nobody can clear it, admins included. This keeps posted revenue consistent with the rules that produced it.
- To use different settings, clone the template, change the copy, and choose the copy as the **Revenue Template** on the contract lines that need it. The copy starts unlocked, with **In Use** unticked.
- A template that is **In Use** can't be deleted: "This template is used by posted revenue, so it can't be deleted. Clone it to change how it recognizes revenue." A template that contract lines use can't be deleted either: "This template is used by N contract line(s). Give them another template first, then delete it."

Changing the template on a contract line that already has posted revenue starts a new segment: the amount recognized so far is kept and only the rest follows the new template.
