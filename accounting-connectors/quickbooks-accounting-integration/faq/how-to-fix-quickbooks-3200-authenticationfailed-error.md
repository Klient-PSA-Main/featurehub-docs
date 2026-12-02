---
title: "How to fix QuickBooks 3200 AuthenticationFailed error"
type: "FAQ"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-03-11"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JbJKAU"
keywords: "3200 AuthenticationFailed, OAuth error, Re-authenticate, Named Credential, QuickBooks error"
---

# How to fix QuickBooks 3200 AuthenticationFailed error

> Click Re-authenticate in the Integration Hub and verify the QB Company ID has no spaces in the Named Credential.

*FAQ · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JbJKAU)*

---

## Question

How do I fix a 3200 AuthenticationFailed error when posting invoices to QuickBooks?

## Answer

This error means your QuickBooks OAuth token has expired, typically after a password change. Navigate to the Integration Hub and click Re-authenticate on the affected company row. This re-initiates the OAuth flow with QuickBooks. Also verify the QB Company ID in your Named Credential has no spaces, as spaces cause an 'Illegal character in opaque part' error. For example, if your Company ID is '9341 4542 1552 8786', remove the spaces to '934145421552 8786'.

This error means your QuickBooks OAuth token has expired, typically after a password change. Navigate to the Integration Hub and click Re-authenticate on the affected company row. This re-initiates the OAuth flow with QuickBooks. Also verify the QB Company ID in your Named Credential has no spaces, as spaces cause an 'Illegal character in opaque part' error. For example, if your Company ID is '9341 4542 1552 8786', remove the spaces to '934145421552 8786'.
