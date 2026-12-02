---
title: "Why does my Resource Request Planner show a loading spinner?"
type: "FAQ"
feature: "Resource Request"
category: "Resource Management"
published: "2026-03-11"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Jt3KAE"
keywords: "resource request planner loading, spinner, not loading, troubleshooting, Klient PSA"
---

# Why does my Resource Request Planner show a loading spinner?

> Troubleshooting guide for Resource Request Planner loading spinner issue. Requires both Project and Project Assignment fields.

*FAQ · [Resource Request](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Jt3KAE)*

---

## Question

Why does my Resource Request Planner show a loading spinner and not display results?

## Answer

The Resource Request Planner requires both a Klient Project and a Project Assignment linked to the Resource Request record. If either lookup field is missing or empty, the planner may display an infinite loading spinner instead of search results. To resolve this: 1) Open the Resource Request record. 2) Verify the Klient Project field is populated. 3) Verify the Project Assignment field is populated. 4) If either is missing, edit the record and add the missing lookup. 5) Click "Search Resources" again. In some cases, the planner action may complete in the background despite the spinner. Navigate back to the Resource Request record to check if the action was processed.

The Resource Request Planner requires both a Klient Project and Project Assignment linked to the Resource Request. If either is missing, the planner may hang. Verify both lookups are populated, then try again.
