---
title: "STAFFY1 - Why did STAFFY1 book a total number of hours instead of hours per day?"
type: "FAQ"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2phKAC"
keywords: "STAFFY1 book hours, hours per day, schedule hours, weekly hours, hours qualifier, booking preview, schedule correction"
---

# STAFFY1 - Why did STAFFY1 book a total number of hours instead of hours per day?

> Because an hours phrase with no qualifier is interpreted as a total spread across the whole period. To book a daily rate, keep the qualifier, for example "8 hours every day" or "8h/day".

*FAQ · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2phKAC)*

---

## Question

Why did STAFFY1 book a total number of hours instead of hours per day?

## Answer

Because an hours phrase with no qualifier is read as a total spread across the whole period. To book a daily rate, keep the qualifier, for example "8 hours every day" or "8h/day".

Because an hours phrase with no qualifier is read as a **total spread across the whole period**. "Book Sam 8 hours on Acme for July" books 8 hours in total across July, not 8 hours a day. To book a daily rate, keep the qualifier: "8 hours every day", "8 a day" or "8h/day".

The wording you choose decides how the hours land:

- **Per day** — "every day" or "daily" books that many hours on each working day.
- **Per week** — "per week" or "20h/week" books that many hours in each week.
- **Weekday split** — "Mon 4, Tue 6" books those hours on those weekdays.
- **Percentage** — "half time" scales against the resource's work schedule.
- **No qualifier** — a total.

**The safeguard is the preview.** Before anything is written, STAFFY1 shows the week-by-week plan for the booking, so a misread phrase is visible immediately: a daily rate shows hours in every week, while a total shows a much smaller spread. Read the preview before confirming.

If hours were already booked wrongly, you do not need to delete and start over. Ask STAFFY1 to change the affected week to the right number and it edits the existing schedule rows, previewing the change first.
