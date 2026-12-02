---
title: "How much data can a Klient Insights dashboard handle?"
type: "FAQ"
feature: "Klient Insights"
category: "Reports & Analytics"
published: "2026-10-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ca8v0AA"
keywords: "Klient Insights, large data, row limits, soql"
---

# How much data can a Klient Insights dashboard handle?

> Lists show up to 2,000 rows; summaries over very large data are read in parts and combined exactly.

*FAQ · [Klient Insights](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ca8v0AA)*

---

## Question

How much data can a Klient Insights dashboard handle?

## Answer

A list shows up to 2,000 rows, and the drill-down pane shows the first 200 records. A summary over very large data is read in parts by date and combined exactly, so totals stay right above 45,000 rows. A query written in SOQL mode can't be split, so when it would be too broad the dashboard asks you to add a filter such as Project or Period.

Question: How much data can a Klient Insights dashboard handle? Answer: A list shows up to 2,000 rows, and the drill-down pane shows the first 200 records. A summary over very large data is read in parts by date and combined exactly, so totals stay right above 45,000 rows. A query written in SOQL mode can't be split, so when it would be too broad the dashboard asks you to add a filter such as Project or Period.
