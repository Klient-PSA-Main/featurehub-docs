---
title: "How do I start follow-up work automatically when a review is approved or rejected?"
type: "FAQ"
feature: "Outcome Review"
category: "Project Management"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjm0AA"
keywords: "outcome review, approved, rejected, record-triggered flow, automation, review status, completion action"
---

# How do I start follow-up work automatically when a review is approved or rejected?

> Use a record-triggered Flow on Outcome Review that runs when Review Status changes to Approved or Rejected.

*FAQ · [Outcome Review](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjm0AA)*

---

## Question

How do I start follow-up work automatically when a review is approved or rejected?

## Answer

Use a record-triggered Flow on Outcome Review that runs when Review Status changes to Approved or Rejected. Klient PSA records the decision and does nothing else, so your Flow decides what happens next. For example, on Approved it might set the task's status or next step, and on Rejected it might notify the person who submitted the work. Because decisions are final, the Flow runs once per decision. The review's Completion Action field holds what the reviewer agreed would happen, for your Flow or a person to act on. When the follow-up is done, the Flow can set Execution Status, Executed At and Execution Result on the review, so reviewers see the result and the Approved - not fully executed list view shows anything left undone. A review dismissed in the Review Queue because its task was already closed is a rejection too, with a note that starts "Dismissed:".

Question: How do I start follow-up work automatically when a review is approved or rejected? Answer: Use a record-triggered Flow on Outcome Review that runs when Review Status changes to Approved or Rejected. Klient PSA records the decision and does nothing else, so your Flow decides what happens next. For example, on Approved it might set the task's status or next step, and on Rejected it might notify the person who submitted the work. Because decisions are final, the Flow runs once per decision. The review's Completion Action field holds what the reviewer agreed would happen, for your Flow or a person to act on. When the follow-up is done, the Flow can set Execution Status, Executed At and Execution Result on the review, so reviewers see the result and the Approved - not fully executed list view shows anything left undone. A review dismissed in the Review Queue because its task was already closed is a rejection too, with a note that starts "Dismissed:".
