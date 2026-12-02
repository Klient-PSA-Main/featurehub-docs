---
title: "Why do I get an error about Klient field tokens and merge fields when sending a Survey?"
type: "FAQ"
feature: "Surveys"
category: "Customer Collaboration"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWSSA4"
keywords: "survey email template, customize survey invitation email, edit project survey email, survey email not working, merge fields vs tokens, token type fields, contact.name merge field broken, begin survey button not working, survey link missing, classic email template edit, project surveys folder, wysiwyg editor email, survey email blank fields, upgrade 39.2 email template, customize survey email html, survey autoresponder email, email templates may contain either klient field tokens or regular merge fields, klient field tokens or regular merge fields but not both, tokens and merge fields error, cannot use both tokens and merge fields, survey email template error, additional email template error, contact your system administrator to update your email templates"
---

# Why do I get an error about Klient field tokens and merge fields when sending a Survey?

> **Error shown:** *Email templates may contain either Klient field tokens or regular merge fields, but not both. Contact your system administrator to update your email templates.* **Why this happens** A Survey email templ

*FAQ · [Surveys](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWSSA4)*

---

## Question

When I try to send a Survey, I get a message saying my email template can't use both Klient field tokens and merge fields. How do I fix it?

## Answer

**Error shown:** *Email templates may contain either Klient field tokens or regular merge fields, but not both. Contact your system administrator to update your email templates.*

**Why this happens**

A Survey email template has to use one style throughout. It can use Klient field tokens, or it can use standard Salesforce merge fields — but not a mix of the two.

- **Klient field tokens:** `[SurveyTitle]`, `[ContactName]`, `[ProjectName]`, `[WelcomeMessage]`, `[UserName]`, `[link]`, `[logo]`
- **Merge fields:** anything in `{!...}` form, for example `{!Krow__Survey_Response__c.Krow__Response_URL__c}`

**Note:** Klient upgrades never update email templates after the first install. The Survey Email Template your org received on day one stays exactly as it was delivered, no matter how many Klient versions you have applied since. **If Klient was initially installed in your org before 2024, the template that shipped with your org used a mix of both styles, so you may need to adjust it before it can be used.**

You will find it under **Setup > Classic Email Templates > Project Surveys > Survey Email Template**.

**Option 1 — convert it to tokens only (quickest)**

Two changes in the WYSIWYG editor:

- Change `{!Contact.Name}` to `[ContactName]`
- Change `{!User.Name}` to `[UserName]`

Everything else in the delivered template is already a token, so this is all it takes.

**Option 2 — convert it to merge fields only**

Replace the entire template body with the merge-type sample in [How do I create a Survey Email Template?](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000010PNKAY) Replacing the whole body is necessary because the Begin Survey button in the delivered template is built on a token.

**Other reasons you may see this message**

Both of these apply only to the **Survey Scheduler**:

- The **Additional Email Template** field accepts token-only templates. Choosing a merge-field template there shows this message even though nothing is mixed.
- A template containing neither tokens nor merge fields also shows this message.

**If you would rather paste a known-good token-only body**

```

<!DOCTYPE html>
<html lang="en">
<head>
<title>Email Template</title>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width">
<meta http-equiv="Content-Type" content="text/html charset=UTF-8" />
</head>
<body style="margin: 0; padding: 0;">
<style type="text/css">
#outlook a{padding:0;} /* Force Outlook to provide a "view in browser" message */
.ExternalClass p, .ExternalClass span, .ExternalClass font, .ExternalClass td {line-height: 100%;}
.ExternalClass {width: 100%;}
body, table, td, a{-webkit-text-size-adjust:100%; -ms-text-size-adjust:100%;} /* Prevent WebKit and Windows mobile changing default text sizes */
table, td{mso-table-lspace:0pt; mso-table-rspace:0pt;} /* Remove spacing between tables in Outlook 2007 and up */
img{-ms-interpolation-mode:bicubic;} /* Allow smoother rendering of resized image in Internet Explorer */
/* RESET STYLES */

a:hover {text-decoration: underline;}
a:visited {text-decoration: none; color: inherit;}
img{border:0; height:auto; line-height:100%; outline:none; text-decoration:none;}
table{border-collapse:collapse !important;}

@media screen and (max-width: 601px){
table[class="responsive-table"] {
width: 100%!important;
}
}
</style>
<table border="0" cellpadding="0" cellspacing="0"  width="100%" bgcolor="#ffffff" style=" font-family:'Arial'; table-layout: fixed;"  >
<tbody>
<tr>
<td  valign="top" align="center" style="padding-top: 30px;">

<img width="150" src="[logo]"></img><br/>

</td>
</tr>
<tr>
<td  valign="top" align="center">
<table border="0" cellpadding="0" cellspacing="0" height="100%" width="600px" class="responsive-table" style="table-layout: fixed; font-family:'Arial';">
<tr>
<td  valign="top" style="padding-top: 10px; padding-bottom: 15px;">
<table cellpadding="0" cellspacing="0"  width="100%" bgcolor="#ffffff" style=" border-top: 1px solid #ddd; border-left: 1px solid #ddd; border-right: 1px solid #ddd;  table-layout: fixed; font-family:'Arial';  border-bottom: 20px solid  #0069aa;">
<tbody>
<tr>
<td  valign="top" style="padding: 30px;">

<h1 style="margin:0; mso-line-height-rule:exactly;">
[SurveyTitle]
</h1>
<p style="line-height: 1.5; font-size: 16px;">
Hi [ContactName]
</p>
<p style="line-height: 1.5; font-size: 16px;">
Project: [ProjectName]
</p>
<p id="wecomeText">[WelcomeMessage]</p>
<table border="0" cellpadding="0" cellspacing="0"  width="100%" style="table-layout: fixed; font-family:'Arial';">
<tbody>
<tr>
<td align="center" style="padding-top: 15px; padding-bottom: 30px;">

<table border="0" cellpadding="0" cellspacing="0" width="250" style="margin: 0; padding: 0; table-layout: fixed; border-radius: 4px;" bgcolor="#0070d2">
<tbody>
<tr>
<td align="center" style="padding-top:6px; padding-bottom:6px;">
<a href="[link]" style=" color: #ffffff; text-decoration: none;   line-height:200%; display:block;">
Begin Survey &rarr;
</a>
</td>
</tr>
</tbody>
</table>

</td>
</tr>
</tbody>
</table>

<p style="line-height: 1.5; ">
Thanks
<br>
[UserName]
</p>
</td>
</tr>
</tbody>
</table>
</td>
</tr>

</table>
</td>
</tr>
<tr>
<td  valign="top" align="center"  style="padding-bottom:100px; color: #999; font-size: 12px">
Powered by Klient
</td>
</tr>

</tbody>
</table>
</body>
</html>
```

**Error shown:** *Email templates may contain either Klient field tokens or regular merge fields, but not both. Contact your system administrator to update your email templates.*

**Why this happens**

A Survey email template has to use one style throughout. It can use Klient field tokens, or it can use standard Salesforce merge fields — but not a mix of the two.

- **Klient field tokens:** `[SurveyTitle]`, `[ContactName]`, `[ProjectName]`, `[WelcomeMessage]`, `[UserName]`, `[link]`, `[logo]`
- **Merge fields:** anything in `{!...}` form, for example `{!Krow__Survey_Response__c.Krow__Response_URL__c}`

**Note:** Klient upgrades never update email templates after the first install. The Survey Email Template your org received on day one stays exactly as it was delivered, no matter how many Klient versions you have applied since. **If Klient was initially installed in your org before 2024, the template that shipped with your org used a mix of both styles, so you may need to adjust it before it can be used.**

You will find it under **Setup > Classic Email Templates > Project Surveys > Survey Email Template**.

**Option 1 — convert it to tokens only (quickest)**

Two changes in the WYSIWYG editor:

- Change `{!Contact.Name}` to `[ContactName]`
- Change `{!User.Name}` to `[UserName]`

Everything else in the delivered template is already a token, so this is all it takes.

**Option 2 — convert it to merge fields only**

Replace the entire template body with the merge-type sample in [How do I create a Survey Email Template?](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000010PNKAY) Replacing the whole body is necessary because the Begin Survey button in the delivered template is built on a token.

**Other reasons you may see this message**

Both of these apply only to the **Survey Scheduler**:

- The **Additional Email Template** field accepts token-only templates. Choosing a merge-field template there shows this message even though nothing is mixed.
- A template containing neither tokens nor merge fields also shows this message.

**If you would rather paste a known-good token-only body**

```

<!DOCTYPE html>
<html lang="en">
<head>
<title>Email Template</title>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width">
<meta http-equiv="Content-Type" content="text/html charset=UTF-8" />
</head>
<body style="margin: 0; padding: 0;">
<style type="text/css">
#outlook a{padding:0;} /* Force Outlook to provide a "view in browser" message */
.ExternalClass p, .ExternalClass span, .ExternalClass font, .ExternalClass td {line-height: 100%;}
.ExternalClass {width: 100%;}
body, table, td, a{-webkit-text-size-adjust:100%; -ms-text-size-adjust:100%;} /* Prevent WebKit and Windows mobile changing default text sizes */
table, td{mso-table-lspace:0pt; mso-table-rspace:0pt;} /* Remove spacing between tables in Outlook 2007 and up */
img{-ms-interpolation-mode:bicubic;} /* Allow smoother rendering of resized image in Internet Explorer */
/* RESET STYLES */

a:hover {text-decoration: underline;}
a:visited {text-decoration: none; color: inherit;}
img{border:0; height:auto; line-height:100%; outline:none; text-decoration:none;}
table{border-collapse:collapse !important;}

@media screen and (max-width: 601px){
table[class="responsive-table"] {
width: 100%!important;
}
}
</style>
<table border="0" cellpadding="0" cellspacing="0"  width="100%" bgcolor="#ffffff" style=" font-family:'Arial'; table-layout: fixed;"  >
<tbody>
<tr>
<td  valign="top" align="center" style="padding-top: 30px;">

<img width="150" src="[logo]"></img><br/>

</td>
</tr>
<tr>
<td  valign="top" align="center">
<table border="0" cellpadding="0" cellspacing="0" height="100%" width="600px" class="responsive-table" style="table-layout: fixed; font-family:'Arial';">
<tr>
<td  valign="top" style="padding-top: 10px; padding-bottom: 15px;">
<table cellpadding="0" cellspacing="0"  width="100%" bgcolor="#ffffff" style=" border-top: 1px solid #ddd; border-left: 1px solid #ddd; border-right: 1px solid #ddd;  table-layout: fixed; font-family:'Arial';  border-bottom: 20px solid  #0069aa;">
<tbody>
<tr>
<td  valign="top" style="padding: 30px;">

<h1 style="margin:0; mso-line-height-rule:exactly;">
[SurveyTitle]
</h1>
<p style="line-height: 1.5; font-size: 16px;">
Hi [ContactName]
</p>
<p style="line-height: 1.5; font-size: 16px;">
Project: [ProjectName]
</p>
<p id="wecomeText">[WelcomeMessage]</p>
<table border="0" cellpadding="0" cellspacing="0"  width="100%" style="table-layout: fixed; font-family:'Arial';">
<tbody>
<tr>
<td align="center" style="padding-top: 15px; padding-bottom: 30px;">

<table border="0" cellpadding="0" cellspacing="0" width="250" style="margin: 0; padding: 0; table-layout: fixed; border-radius: 4px;" bgcolor="#0070d2">
<tbody>
<tr>
<td align="center" style="padding-top:6px; padding-bottom:6px;">
<a href="[link]" style=" color: #ffffff; text-decoration: none;   line-height:200%; display:block;">
Begin Survey &rarr;
</a>
</td>
</tr>
</tbody>
</table>

</td>
</tr>
</tbody>
</table>

<p style="line-height: 1.5; ">
Thanks
<br>
[UserName]
</p>
</td>
</tr>
</tbody>
</table>
</td>
</tr>

</table>
</td>
</tr>
<tr>
<td  valign="top" align="center"  style="padding-bottom:100px; color: #999; font-size: 12px">
Powered by Klient
</td>
</tr>

</tbody>
</table>
</body>
</html>
```
