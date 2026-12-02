---
title: "How do I create a Survey Email Template?"
type: "FAQ"
feature: "Surveys"
category: "Customer Collaboration"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000010PNKAY"
keywords: "survey email template, visualforce survey email template, begin survey button code, sample survey template, customize survey email, embed survey question in email, survey template upgrade considerations, classic email template surveys, project surveys folder"
---

# How do I create a Survey Email Template?

> As of **Klient v48.3**, we are offering two basic email templates that ou can either use as is or customize to your needs: - **Sample Survey Email Template: **A merge-type, text email template that is easy to customize. 

*FAQ · [Surveys](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000010PNKAY)*

---

## Question

I want to create a VisualForce email template to send surveys to my customers. Does Klient offer a basic model that I can use as a starting point?

## Answer

As of **Klient v48.3**, we are offering two basic email templates that ou can either use as is or customize to your needs:

- **Sample Survey Email Template: **A merge-type, text email template that is easy to customize.
- **Sample Survey Email Template - with embedded question:** A Visualforce email template in which you can embed a Survey Question.

To use these templates, go to **Setup > Classic Email Templates** and select the **Project Surveys** folder.

!

## Upgrade considerations

If you are upgrading to **Klient v49.2** or later from an earlier version, you must update any existing email template containing the **Begin Survey** button for your customized text to display in the email. To do so, replace the button code with the following:

>

`<a href="{!Krow__Survey_Response__c.Krow__Response_URL__c}" style=" color: [#ffffff]; text-decoration: none; line-height:200%; display:block;">
`` <span>
`` {!NullValue(Krow__Survey__c.Krow__Begin_Survey_Text__c,'Begin Survey')}
`` </span>
```` <span> &rarr;</span>
</a>`

## []Survey Email Templates

If you do not have access to our email templates out of the box, you can use the samples provided below. Simply create a new template of the corresponding **Type** and copy-paste the sample text into the **email body** field.

Click the names in the list below to access the desired template:

- [Klient v48.3 and later - Sample Survey Email Template with embedded question (Visualforce)](#SampleSurveyEmailTemplateWQuestion48.3)
- [Klient v49.1.1 and earlier - Sample Survey Email Template (Custom)](#SampleSurveyEmailTemplate49.1.1)
- [Klient v49.2 and later - Sample Survey Email Template (Custom)](#SampleSurveyEmailTemplate49.2)

###

### []Sample Survey Email Template - with embedded question (Klient v48.3 and later)

[(Back to top)](#TemplateList)

***Note:** Use this sample if you are currently using **Klient v48.3** and later.*

**Type:** Visualforce

>

`<!-- While using any object relationship name or field name in email template, then please append namespace before it. For example :- {!relatedTo.Krow__Survey__r.Krow__Welcome_Note__c} -->
<messaging:emailTemplate subject="Klient Survey" recipientType="Contact" relatedToType="Krow__Survey_Response__c">
<messaging:htmlEmailBody >
<html lang="en">
<head>
<title>Email Template</title>
<meta charset="utf-8"></meta>
<meta name="viewport" content="width=device-width"></meta>
<meta http-equiv="Content-Type" content="text/html charset=UTF-8" ></meta>
</head>
<body style="margin: 0; padding: 0;">
<table border="0" cellpadding="0" cellspacing="0" width="100%" bgcolor="#ffffff" style=" font-family:'Arial'; table-layout: fixed;" >
<tbody>
<tr>
<td valign="top" align="center" style="padding-top: 30px;">

<img width="150" src="{!relatedTo.Krow__Logo_Url__c}"></img><br/>

</td>
</tr>
<tr>
<td valign="top" align="center">
<table border="0" cellpadding="0" cellspacing="0" height="100%" width="1050px" class="responsive-table" style="table-layout: fixed; font-family:'Arial';">
<tr>
<td valign="top" style="padding-top: 10px; padding-bottom: 15px;">
<table cellpadding="0" cellspacing="0" width="100%" bgcolor="#ffffff" style=" border-top: 1px solid #ddd; border-left: 1px solid #ddd; border-right: 1px solid #ddd; table-layout: fixed; font-family:'Arial'; border-bottom: 20px solid #0069aa;width: 800px;margin-left: 126px;">
<tbody>
<tr>
<td valign="top" style="padding: 30px;">

<h1 style="margin:0; mso-line-height-rule:exactly;color: #000000;">
{!relatedTo.Krow__Survey__r.Name}
</h1>
<p style="line-height: 1.5; font-size: 16px;color: #000000;">
Hi {!relatedTo.Krow__Contact_Name__c}
</p>
<apex:outputText value="{!relatedTo.Krow__Survey__r.Krow__Welcome_Note__c}" escape="false" />
<!-- before clone please uncomment the below line and comment the line which has c:SurveyComponent -->
<!-- <Krow:SurveyComponent responseId="{!relatedTo.Id}" questionId="{!relatedTo.Krow__Survey__r.Krow__Question_Embedded_In_Email__c}"/> -->
<c:SurveyComponent responseId="{!relatedTo.Id}" questionId="{!relatedTo.Krow__Survey__r.Krow__Question_Embedded_In_Email__c}"/>

<p style="line-height: 1.5;font-size: 16px;color: #000000;">
Thanks
<br/>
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
<td valign="top" align="center" style="padding-bottom:100px; color: #999; font-size: 12px">
Powered By Klient
</td>
</tr>

</tbody>
</table>
</body>
</html>
</messaging:htmlEmailBody>
</messaging:emailTemplate>`

### []Sample Survey Email Template (Klient version 49.1.1 and earlier)

[(Back to top)](#TemplateList)

**Type:** Custom

>

`<!DOCTYPE html>`
`<html lang="en">`
`<head>`
` <title>Email Template</title>`
` <meta charset="utf-8">`
` <meta name="viewport" content="width=device-width">`
` <meta http-equiv="Content-Type" content="text/html charset=UTF-8" />`
`</head>`
`<body style="margin: 0; padding: 0;">`
`<style type="text/css">`
` #outlook a{padding:0;} /* Force Outlook to provide a "view in browser" message */`
` .ExternalClass p, .ExternalClass span, .ExternalClass font, .ExternalClass td {line-height: 100%;}`
` .ExternalClass {width: 100%;}`
` body, table, td, a{-webkit-text-size-adjust:100%; -ms-text-size-adjust:100%;} /* Prevent WebKit and Windows mobile changing default text sizes */`
` table, td{mso-table-lspace:0pt; mso-table-rspace:0pt;} /* Remove spacing between tables in Outlook 2007 and up */`
` img{-ms-interpolation-mode:bicubic;} /* Allow smoother rendering of resized image in Internet Explorer */`
` /* RESET STYLES */`
` `
` a:hover {text-decoration: underline;}`
` a:visited {text-decoration: none; color: inherit;}`
` img{border:0; height:auto; line-height:100%; outline:none; text-decoration:none;}`
` table{border-collapse:collapse !important;}`
` `
` @media screen and (max-width: 601px){`
` table[class="responsive-table"] {`
` width: 100%!important;`
` }`
` }`
`</style>`
` <table border="0" cellpadding="0" cellspacing="0" width="100%" bgcolor="#ffffff" style=" font-family:'Arial'; table-layout: fixed;" >`
` <tbody>`
` <tr>`
` <td valign="top" align="center" style="padding-top: 30px;">`
` `
` <img width="150" src="{!Krow__Survey_Response__c.Krow__Logo_URL__c}"></img><br/>`
` `
` </td>`
` </tr>`
` <tr>`
` <td valign="top" align="center">`
` <table border="0" cellpadding="0" cellspacing="0" height="100%" width="600px" class="responsive-table" style="table-layout: fixed; font-family:'Arial';">`
` <tr>`
` <td valign="top" style="padding-top: 10px; padding-bottom: 15px;">`
` <table cellpadding="0" cellspacing="0" width="100%" bgcolor="#ffffff" style=" border-top: 1px solid #ddd; border-left: 1px solid #ddd; border-right: 1px solid #ddd; table-layout: fixed; font-family:'Arial'; border-bottom: 20px solid #0069aa;">`
` <tbody>`
` <tr>`
` <td valign="top" style="padding: 30px;">`
` `
` <h1 style="margin:0;color: #000000;mso-line-height-rule:exactly;">`
` {!Krow__Survey_Response__c.Krow__Survey_Name__c}`
` </h1>`
` <p style="line-height: 1.5; font-size: 16px;color: #000000;">`
` Hi {!Contact.Name}`
` </p>`
` <p style="line-height: 1.5; font-size: 16px;color: #000000;">`
` Project: {!Krow__Survey_Response__c.Krow__Krow_Project__c}`
` </p>`
` <p id="wecomeText">{!Krow__Survey_Response__c.Krow__Welcome_Note__c}</p>`
` <table border="0" cellpadding="0" cellspacing="0" width="100%" style="table-layout: fixed; font-family:'Arial';">`
` <tbody>`
` <tr>`
` <td align="center" style="padding-top: 15px; padding-bottom: 30px;">`
` `

` <table border="0" cellpadding="0" cellspacing="0" width="250" style="margin: 0; padding: 0; table-layout: fixed; border-radius: 4px;" bgcolor="#0070d2">`
` <tbody>`
` <tr>`
` <td align="center" style="padding-top:6px; padding-bottom:6px;">`
` <a href="{!Krow__Survey_Response__c.Krow__Response_URL__c}" style=" color: #ffffff; text-decoration: none; line-height:200%; display:block;">`
` Begin Survey &rarr;`
` </a>`
` </td>`
` </tr>`
` </tbody>`
` </table>`
` `
` </td>`
` </tr>`
` </tbody>`
` </table>`
` `
` <p style="line-height: 1.5; color: #000000; font-size: 16px;">`
` Thanks`
` <br>`
` {!User.Name}`
` </p>`
` </td>`
` </tr>`
` </tbody>`
` </table>`
` </td>`
` </tr>`
` `
` </table>`
` </td>`
` </tr>`
` <tr>`
` <td valign="top" align="center" style="padding-bottom:100px; color: #999; font-size: 12px">`
` Powered By Klient`
` </td>`
` </tr>`
` `
` </tbody>`
` </table>`
`</body>`
`</html>`

###

### []Sample Survey Email Template (Klient v49.2 and later)

[(Back to top)](#TemplateList)

***Note:** Use this sample if you are currently using **Klient v49.2** or later.*

**Type:** Custom

>

`<!DOCTYPE html>`
`<html lang="en">`
`<head>`
` <title>Email Template</title>`
` <meta charset="utf-8">`
` <meta name="viewport" content="width=device-width">`
` <meta http-equiv="Content-Type" content="text/html charset=UTF-8" />`
`</head>`
`<body style="margin: 0; padding: 0;">`
`<style type="text/css">`
` #outlook a{padding:0;} /* Force Outlook to provide a "view in browser" message */`
` .ExternalClass p, .ExternalClass span, .ExternalClass font, .ExternalClass td {line-height: 100%;}`
` .ExternalClass {width: 100%;}`
` body, table, td, a{-webkit-text-size-adjust:100%; -ms-text-size-adjust:100%;} /* Prevent WebKit and Windows mobile changing default text sizes */`
` table, td{mso-table-lspace:0pt; mso-table-rspace:0pt;} /* Remove spacing between tables in Outlook 2007 and up */`
` img{-ms-interpolation-mode:bicubic;} /* Allow smoother rendering of resized image in Internet Explorer */`
` /* RESET STYLES */`
` `
` a:hover {text-decoration: underline;}`
` a:visited {text-decoration: none; color: inherit;}`
` img{border:0; height:auto; line-height:100%; outline:none; text-decoration:none;}`
` table{border-collapse:collapse !important;}`
` `
` @media screen and (max-width: 601px){`
` table[class="responsive-table"] {`
` width: 100%!important;`
` }`
` }`
`</style>`
` <table border="0" cellpadding="0" cellspacing="0" width="100%" bgcolor="#ffffff" style=" font-family:'Arial'; table-layout: fixed;" >`
` <tbody>`
` <tr>`
` <td valign="top" align="center" style="padding-top: 30px;">`
` `
` <img width="150" src="{!Krow__Survey_Response__c.Krow__Logo_URL__c}"></img><br/>`
` `
` </td>`
` </tr>`
` <tr>`
` <td valign="top" align="center">`
` <table border="0" cellpadding="0" cellspacing="0" height="100%" width="600px" class="responsive-table" style="table-layout: fixed; font-family:'Arial';">`
` <tr>`
` <td valign="top" style="padding-top: 10px; padding-bottom: 15px;">`
` <table cellpadding="0" cellspacing="0" width="100%" bgcolor="#ffffff" style=" border-top: 1px solid #ddd; border-left: 1px solid #ddd; border-right: 1px solid #ddd; table-layout: fixed; font-family:'Arial'; border-bottom: 20px solid #0069aa;">`
` <tbody>`
` <tr>`
` <td valign="top" style="padding: 30px;">`
` `
` <h1 style="margin:0;color: #000000;mso-line-height-rule:exactly;">`
` {!Krow__Survey_Response__c.Krow__Survey_Name__c}`
` </h1>`
` <p style="line-height: 1.5; font-size: 16px;color: #000000;">`
` Hi {!Contact.Name}`
` </p>`
` <p style="line-height: 1.5; font-size: 16px;color: #000000;">`
` Project: {!Krow__Survey_Response__c.Krow__Krow_Project__c}`
` </p>`
` <p id="wecomeText">{!Krow__Survey_Response__c.Krow__Welcome_Note__c}</p>`
` <table border="0" cellpadding="0" cellspacing="0" width="100%" style="table-layout: fixed; font-family:'Arial';">`
` <tbody>`
` <tr>`
` <td align="center" style="padding-top: 15px; padding-bottom: 30px;">`
` `

` <table border="0" cellpadding="0" cellspacing="0" width="250" style="margin: 0; padding: 0; table-layout: fixed; border-radius: 4px;" bgcolor="#0070d2">`
` <tbody>`
` <tr>`
` <td align="center" style="padding-top:6px; padding-bottom:6px;">`
` <a href="{!Krow__Survey_Response__c.Krow__Response_URL__c}" style=" color: [#ffffff]; text-decoration: none; line-height:200%; display:block;">
<span>
{!NullValue(Krow__Survey__c.Krow__Begin_Survey_Text__c,'Begin Survey')}
</span>
<span> &rarr;</span>
</a>
</td>`
` </tr>`
` </tbody>`
` </table>`
` `
` </td>`
` </tr>`
` </tbody>`
` </table>`
` `
` <p style="line-height: 1.5; color: #000000; font-size: 16px;">`
` Thanks`
` <br>`
` {!User.Name}`
` </p>`
` </td>`
` </tr>`
` </tbody>`
` </table>`
` </td>`
` </tr>`
` `
` </table>`
` </td>`
` </tr>`
` <tr>`
` <td valign="top" align="center" style="padding-bottom:100px; color: #999; font-size: 12px">`
` Powered By Klient`
` </td>`
` </tr>`
` `
` </tbody>`
` </table>`
`</body>`
`</html>`

``

``

``

``
