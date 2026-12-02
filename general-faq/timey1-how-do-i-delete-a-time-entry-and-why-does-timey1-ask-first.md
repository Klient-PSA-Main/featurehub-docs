---
title: "TIMEY1 - How do I delete a time entry, and why does TIMEY1 ask first?"
type: "FAQ"
feature: ""
category: ""
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cQkf0AE"
keywords: ""
---

# TIMEY1 - How do I delete a time entry, and why does TIMEY1 ask first?

> Ask TIMEY1 to delete it and say yes to its question. It names the row and its real dates first, because the row is found from what you typed and could be the wrong one.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cQkf0AE)*

---

**Ask TIMEY1 to delete it, then say yes.** Before anything is deleted, TIMEY1 names the row it found with its real dates and hours — for example *Delete Project / Task — Fri 25 Sep 1h? Say yes to delete it, or no to keep it.*

It asks because the row is found from what you typed, and that can be the wrong one — the same task in another week, for example. The question shows the dates, so you can see which row it means before anything goes. Only a plain yes to that question deletes, within about five minutes; a no keeps the row and closes the question.

- **A row with hours on more than one day** is deleted whole, and the question says so. To clear just one day, set that day's hours to 0 instead.
- **To point at a row exactly**, say **show my timesheet for last week** (or this week), then name the row by its number or by what is on it, for example *remove row 4* or *drop the lunch row*. TIMEY1 shows the line it will remove and removes it only after you say yes.
- **Submitted and approved weeks**, and PTO and holiday rows, cannot be deleted.

TIMEY1 checks that the row is really gone before it tells you it was deleted, and says so if it is still on your timesheet.

If a delete keeps asking and never goes through, ask your administrator to check the `TimeyCache` Platform Cache allocation: with 0 MB the confirmation cannot be remembered.
