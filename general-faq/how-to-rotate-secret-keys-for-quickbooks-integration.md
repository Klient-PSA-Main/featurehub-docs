---
title: "How to rotate Secret Keys for Quickbooks Integration"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000007kqvKAA"
keywords: "rotate quickbooks secret, regenerate consumer key, connected app secret rotation, refresh qbo client secret, intuit developer keys, update auth provider secret, rotate api credentials, quickbooks connection security, change client secret, connected app credentials, security key rotation"
---

# How to rotate Secret Keys for Quickbooks Integration

> First, note that the QBO connected App is very safe and since you created the QBO app for your own use, you are the sole user of this secret user/key which highly reduces the risk of any breach. Here are the instructions

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000007kqvKAA)*

---

## Question

We received some notifications in Salesforce Marketing Cloud Account Engagement that said we should be rotating consumer key and consumer secrets for all connected apps. Do you have instructions on how to rotate the secret key for Klient to Quickbooks integration?

## Answer

First, note that the QBO connected App is very safe and since you created the QBO app for your own use, you are the sole user of this secret user/key which highly reduces the risk of any breach.

Here are the instructions from Quickbooks :

Steps to Rotate the Client Secret:

- **Sign in to your Intuit Developer account:** Access the developer dashboard where your applications are managed.
- **Navigate to your app:** Select the specific application for which you want to rotate the Client Secret.
- **Access Keys & OAuth settings:** Within the app's settings, locate the "Keys & Credentials" or similar section.
- **Rotate the Client Secret:** You should find an option to rotate or regenerate the Client Secret. Clicking this will generate a new secret.

Important Considerations:

- **Immediate Invalidation:** When you rotate the Client Secret, the old secret is immediately invalidated. Any applications using the old secret will no longer be able to authenticate.
- **Update Your Application:** After rotating the Client Secret, you must update your application's configuration with the new Client Secret to ensure continued access to QuickBooks Online.
- **Impact on Tokens:** Rotating the Client Secret does not invalidate existing access tokens or refresh tokens. These tokens will continue to function until they expire or are revoked by the user.
- **Secure Storage:** Always store your Client Secret securely and avoid hardcoding it directly into your application's code. Use environment variables, secure configuration files, or a secrets management service.

You can find your QBO App to rotate the secret key at this URL : [https://developer.intuit.com/workspaces](https://developer.intuit.com/workspaces)

![2025-11-03_8-33-15](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=068N300000mw08x&operationContext=CHATTER&contentId=05TN300000xrcrz&page=0)In Salesforce, you then need to go to Setup->Auth.Providers and find your QBO integration entry. (name can be different from screenshot)

![2025-11-03_8-34-13](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=068N300000mwDNx&operationContext=CHATTER&contentId=05TN300000xrujw&page=0)Once you save this Auth.Provider, it should bring you to a QBO login page so make sure you are ready with your QB credentials.

As the Quickbooks suggest existing tokens continue to work and will only consider the new secret when getting new set of connection tokens. Nonetheless, I would recommend doing this rotation outside operating hours.
