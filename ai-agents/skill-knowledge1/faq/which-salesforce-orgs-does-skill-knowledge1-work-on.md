---
title: "Which Salesforce orgs does SKILL Knowledge1 work on?"
type: "FAQ"
feature: "SKILL Knowledge1"
category: "AI Agents"
published: "2026-06-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZPVKA4"
keywords: "Klient Knowledge skill, supported orgs, Lightning Knowledge, standard fields only, no custom schema, any Knowledge org, portability"
---

# Which Salesforce orgs does SKILL Knowledge1 work on?

> Any org with Lightning Knowledge enabled — standard fields only, no custom schema required; custom fields are an optional passthrough.

*FAQ · [SKILL Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZPVKA4)*

---

## Question

Which Salesforce orgs does SKILL Knowledge1 work on?

## Answer

Any Salesforce org with Lightning Knowledge enabled. SKILL Knowledge1 uses only the standard Lightning Knowledge fields every Knowledge org already has — Title, UrlName, Summary, Language, the three channel-visibility flags, and the rich-text body (the server auto-discovers your body field, so no field name is hardcoded). It assumes no custom fields, no custom picklists, and no record types, which is exactly what lets it work unchanged across different Knowledge bases. If your org has added its own custom fields, they are an optional passthrough — never required. The one thing it cannot do is set up Knowledge itself: if the org has no rich-text body field yet, an administrator must add one first, as that is an org-configuration step rather than something the skill works around.

Question: Which Salesforce orgs does SKILL Knowledge1 work on? Answer: Any Salesforce org with Lightning Knowledge enabled. SKILL Knowledge1 uses only the standard Lightning Knowledge fields every Knowledge org already has — Title, UrlName, Summary, Language, the three channel-visibility flags, and the rich-text body (the server auto-discovers your body field, so no field name is hardcoded). It assumes no custom fields, no custom picklists, and no record types, which is exactly what lets it work unchanged across different Knowledge bases. If your org has added its own custom fields, they are an optional passthrough — never required. The one thing it cannot do is set up Knowledge itself: if the org has no rich-text body field yet, an administrator must add one first, as that is an org-configuration step rather than something the skill works around.
