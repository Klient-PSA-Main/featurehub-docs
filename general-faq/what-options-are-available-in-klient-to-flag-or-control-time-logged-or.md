---
title: "What options are available in Klient to flag or control time logged or scheduled beyond estimated hours?"
type: "FAQ"
feature: ""
category: ""
published: "2026-02-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000090jxKAA"
keywords: ""
---

# What options are available in Klient to flag or control time logged or scheduled beyond estimated hours?

> Klient provides several methods to control, validate, and monitor time against estimates: • **Prevent scheduling beyond estimated hours:** Use a **Validation Rule on Task Assignment** to check if Task Assignment Hours ex

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000090jxKAA)*

---

## Question

What options are available in Klient to flag or control time logged or scheduled beyond estimated hours?

## Answer

Klient provides several methods to control, validate, and monitor time against estimates:

• **Prevent scheduling beyond estimated hours:**
Use a **Validation Rule on Task Assignment** to check if Task Assignment Hours exceed the Task’s Estimated Hours. This triggers a UI error and prevents users from scheduling more hours than estimated.

• **Prevent logging time beyond estimated hours:**
Enable the out-of-the-box setting in **Klient Timesheet Configuration (Custom Setting)**: **“Validate Against Project Hours”**. When enabled, users cannot submit a timesheet if total hours exceed the Project’s Estimated Hours.

• **Trigger a notification when scheduled hours exceed the estimate:**
Create a **Custom Flow** that sends an email alert when specific Klient Project fields indicate over-scheduling.

• **Trigger a notification when logged time exceeds the estimate:**
Use a **Custom Flow** to send alerts when actual logged time surpasses estimates. Optionally, add a **Rich Text component on the Lightning Page** with visibility controlled by the Project’s Overage checkbox.

• **Flag or report on estimated vs. actual variance for PM visibility:**
Use a **Report** or a **status indicator on the Project** that leverages the existing field: **Act_VS_Est_Hours**.
