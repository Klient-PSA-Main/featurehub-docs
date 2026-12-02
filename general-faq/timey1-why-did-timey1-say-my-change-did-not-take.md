---
title: "TIMEY1 - Why did TIMEY1 say my change did not take?"
type: "FAQ"
feature: ""
category: ""
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJ8zKAG"
keywords: ""
---

# TIMEY1 - Why did TIMEY1 say my change did not take?

> Klient PSA owns some fields, so TIMEY1 reports the value the record actually holds after a write rather than the one you asked for — a refused date clear, a clamped due date, or billable inherited from the project.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJ8zKAG)*

---

## Question

Why did TIMEY1 say my change did not take?

## Answer

Klient PSA owns some fields, so its own logic can put a value back, adjust it or decline it, and TIMEY1 reports the value the record actually holds rather than the one you asked for. A timesheet line that is refused is reported as not saved, with the reason. If a reply claims a save, submit, undo or rule that did not happen, TIMEY1 replaces it with "I couldn't confirm that change, so check it before you carry on."

Because Klient PSA owns some fields, and TIMEY1 reports what the record actually holds after a write rather than repeating back what you asked for.

A save that succeeds is not the same as a value that stuck: Klient PSA's own logic runs around the write and can put a value back, adjust it, or decline it. The three you are most likely to meet:

- **Clearing a due date** — Klient PSA puts one straight back, so the field does not stay empty. TIMEY1 tells you the date the task still carries.
- **A due date earlier than the task's start date** — it is moved to the start date. TIMEY1 reports the stored date, not the one you gave.
- **Making a task billable on a non-billable project** — billable comes from the project, so the task cannot be made billable on its own. TIMEY1 says it is still non-billable.

The behaviour is general rather than limited to those three: the value TIMEY1 reports is the value read back from the record. Where several fields are set at once, each is reported on its own, so one overridden field does not put the others in doubt.

**A timesheet line that is refused is reported as not saved, with the reason**, for example a project your administrator's Agent Instructions exclude. The other lines in the same request are still saved.

**"❓ I couldn't confirm that change, so check it before you carry on."** is a different message. TIMEY1's replies only say what actually happened: if a reply claims a save, a submit, an undo or a rule that did not happen, TIMEY1 replaces it with an honest message like this one rather than let you rely on it. To check, say **show my timesheet for today** (or the day you meant), then tell TIMEY1 the change in your own words, for example *make Monday 2h on the Daily Scrum row*. If you were editing a draft row, say **show my draft** instead.
