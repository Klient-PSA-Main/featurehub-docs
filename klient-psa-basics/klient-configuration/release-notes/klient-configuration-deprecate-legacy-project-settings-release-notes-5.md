---
title: "Klient Configuration — Deprecate Legacy Project Settings — Release Notes — 51.7"
type: "Release Notes"
feature: "Klient Configuration"
category: "Klient PSA Basics"
published: "2026-06-08"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACRJKA4"
keywords: "Klient Configuration, Disable New Project Creation, Disable Project Template Creation, deprecated, custom setting, legacy, My Project, project settings"
---

# Klient Configuration — Deprecate Legacy Project Settings — Release Notes — 51.7

> Release 51.7 patch: deprecated two legacy custom setting fields (Disable New Project Creation and Disable Project Template Creation) that applied only to the retired My Project page — labels, help text, and descriptions 

*Release Notes · [Klient Configuration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACRJKA4)*

---

# Klient Configuration: Deprecate Legacy Project Settings

**Release 51.7 — Fix**

## What Changed

Two checkbox fields in Klient's custom settings have been relabeled **Deprecated** to prevent admin confusion. Both fields controlled behavior that was tied exclusively to the *My Project* page, which was retired in an earlier release.

- **Krow User Configuration → Disable New Project Creation** (`Krow__Disable_New_Project_Creation__c`) — label, inline help, and description now read "Deprecated".
- **Project Settings → Disable Project Template Creation** (`Disable_Project_Template_Creation__c`) — label, inline help, and description now read "Deprecated".

No field values, default values, or logic were changed. Existing records are unaffected. The fields remain in the schema but should not be enabled for new configurations.

*Release 51.7*
