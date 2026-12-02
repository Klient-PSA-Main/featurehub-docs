---
title: "Why do I get an error message when I try to upgrade to the latest version of Klient?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Px4QCAS"
keywords: "upgrade error unmanaged tab, package upgrade cannot create tab, timesheet split tab error on install, delete custom tab to upgrade, install fails duplicate tab, cant upgrade klient error message, custom object tab already exists fix, remove problematic tab upgrade"
---

# Why do I get an error message when I try to upgrade to the latest version of Klient?

> If you get this error message, you must delete the custom **Timesheet Split** tab to successflly upgrade Klient. This will not affect the Timesheet Splits records themselves, only the custom Timesheet Split tab. Follow t

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Px4QCAS)*

---

## Question

I tried to upgrading my organization's environment to the latest version of Klient and got this error message:

```

1. (Timesheet_Split__c) Unmanaged custom object tab already exists, package upgrade cannot create another tab. Timesheet_Split__c: Unmanaged custom object tab already exists, package upgrade cannot create another tab.'
```

What should I do?

## Answer

If you get this error message, you must delete the custom **Timesheet Split** tab to successflly upgrade Klient. This will not affect the Timesheet Splits records themselves, only the custom Timesheet Split tab.

Follow these steps to remove the problematic tab:

1. Navigate to **Setup**.
2. In the Quick Find box, type and select **Tabs**.
3. Under **Custom Object Tabs**, delete the **Timesheet Splits** tab.

Once the custom Timesheet Splits tab has been deleted, you can carry on with the upgrade process as usual.
