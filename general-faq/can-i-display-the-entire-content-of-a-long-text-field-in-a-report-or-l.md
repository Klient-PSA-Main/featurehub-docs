---
title: "Can I display the entire content of a long text field in a report or list view?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkHeCAK"
keywords: "255 character limit report, long text truncated report, show full text field, rich text area report, time comment cut off, display more than 255 characters, long text area list view, export report full text, notes truncated report, field text shortened report"
---

# Can I display the entire content of a long text field in a report or list view?

> **Long Text Area** fields, such as Time Comment, can accept up to 32,768 characters. However, Salesforce will only display the first 255 characters of any Long Text Area or Rich Text Area field in reports and list views.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkHeCAK)*

---

## Question

Can I display the entire content of a long text area or rich text area field in a report or list view?

## Answer

**Long Text Area** fields, such as Time Comment, can accept up to 32,768 characters. However, Salesforce will only display the first 255 characters of any Long Text Area or Rich Text Area field in reports and list views. Unfortunately, there's no way to increase this limit to display more than 255 characters.

As a workaround, you can export a report containing the Long Text Area field as **Details Only **(CSV format). The exported file can then be opened in Excel, wichi does not have any character limit. Note that exporting reports using **Formatted Report** (Lightning) or **Printable View** (Classic) will truncate Long Text Area and Rich Text Area fields to 255 characters, and won't show more than what you can see on the report run page.

Many other Salesforce users have requested the ability to display the full content of long text fields in reports. You can follow updates from the Salesforce product team on **Ideaexchange**:
[More than 255 characters in a Long Text Area Custom Field is not visible in the report](https://ideas.salesforce.com/s/idea/a0B8W00000Gdlv2UAB/more-than-255-characters-in-a-long-text-area-custom-field-is-not-visible-in-the)
