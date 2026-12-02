---
title: "Can Klient keep track of historical exchange rates and values when using multi-currency?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI3nCAG"
keywords: "historical exchange rate, currency conversion history, lock exchange rate invoice, multi-currency converted amount, exchange rate at invoice date, save exchange rate with flow, currency rate not historical, converted amount uses current rate, freeze exchange rate"
---

# Can Klient keep track of historical exchange rates and values when using multi-currency?

> Klient does not support historical exchange rates. The "(converted)" amounts you see on records and reports after enabling multi-currency will always use the current exchange rate. A potential workaround is to create a c

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI3nCAG)*

---

## Question

Can Klient keep track of historical exchange rates and values when using multi-currency?

## Answer

Klient does not support historical exchange rates. The "(converted)" amounts you see on records and reports after enabling multi-currency will always use the current exchange rate.

A potential workaround is to create a custom field to save the exchange rate at a critical time in a record's life, such as when an invoice is generated or posted (a flow can easily do that). This allows you to create additional custom formula fields to calculate the exact historical value of a record in your corporate rate.
