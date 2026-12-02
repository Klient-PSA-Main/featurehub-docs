---
title: "Does SKILL Assignment 1 understand '4 hours a day' versus '4 hours'?"
type: "FAQ"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFa1KAG"
keywords: ""
---

# Does SKILL Assignment 1 understand "4 hours a day" versus "4 hours"?

> Yes, and the distinction matters. A per-day rate, a weekly total and a period total produce very different bookings, and the skill preserves exactly what you said.

*FAQ · [SKILL Assignment1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFa1KAG)*

---

**Question:** Does SKILL Assignment 1 understand "4 hours a day" versus "4 hours"?

**Answer:** Yes, and the distinction is the point. "4 hours every day" is a **per-day rate** — twenty hours in a standard week. "4 hours" with no qualifier is a **total for the whole period**, spread thinly across it. Collapsing the first into the second produces a booking wrong by a factor of five that still looks perfectly reasonable on screen, so the skill preserves the qualifier you actually used — per day, per week, a percentage, or a plain total. It also shapes the hours to the person's own standard week: someone who works four nine-hour days is booked across four days, not five. If your phrasing is genuinely ambiguous it asks one short question rather than guessing.
