---
title: "Why is the Consultant Execution Dashboard empty?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002ZphKAE"
keywords: "consultant execution dashboard empty, dashboard no data, dashboard shows zero, we can't draw this chart, dynamic dashboard, view dashboard as viewer, dashboard blank, dashboard not showing my data, 5 dynamic dashboards limit, dashboard viewer setting"
---

# Why is the Consultant Execution Dashboard empty?

> The Consultant Execution Dashboard is designed to run dynamically and adjust the data based on the user viewing the dashboard. A system administrator must adjust the properties of the dashboard for it to run dynamically.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002ZphKAE)*

---

## Question

When a user opens the Consultant Execution Dashboard, components either show a zero or "We can't draw this chart because there is no data".

## Answer

The Consultant Execution Dashboard is designed to run dynamically and adjust the data based on the user viewing the dashboard. A system administrator must adjust the properties of the dashboard for it to run dynamically.

Edit the dashboard, click the Properties button, and change the **View Dashboard As** setting to **The dashboard viewer**. Save the new properties and save the dashboard. Any user accessing the dashboard should now be presented with their metrics.

!

You may get an error when saving the dashboard. Each Salesforce org is given 5 dynamic dashboards ([learn more about dynamic dashboards here](https://help.salesforce.com/s/articleView?id=sf.dashboards_dynamic_overview.htm&type=5)). You won't be able to use the Consultant Execution Dashboard if you already have 5 dynamic dashboards in your org. Additional dynamic dashboards can be purchased from Salesforce.
