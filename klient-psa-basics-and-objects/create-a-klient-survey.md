---
title: "Create a Klient Survey"
type: "Help Article"
feature: ""
category: ""
published: "2025-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Pxi8CAC"
keywords: ""
---

# Create a Klient Survey

> Learn how to create a customized survey to send your customers and gain valuable business insight.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Pxi8CAC)*

---

##### Table Of Contents

- [Overview](#LNVACAW7bjM)
- [Prerequisites](#LNVACAwAY3w)

  - [Required Version](#LNVACAnPuE5)
  - [User Permissions](#LNVACAC83H3)
  - [Custom Settings](#LNVACAe2RMl)
  - [Existing Data](#LNVACAMxdeD)
  - [Create a New Survey](#LNVACAZ7NHv)
  - [Add Questions](#LNVACAtQHar)
  - [Define the Branding](#LNVACAZqpJW)
  - [Edit an Existing Survey](#LNVACA3pnuR)

- [Related Articles](#LNVACAbIBMQ)

---

# Create a Klient Survey

# Overview

Surveys are a great way to monitor customer satisfaction. By tracking your users’ opinions of your organization and the services it offers, you can make insightful decisions that will help your business grow without losing sight of your target market.

Klient offers various tools to help you build and send surveys, compile responses, and analyze the results. You can even take advantage of our platform’s powerful capabilities to create contact lists and set up survey schedules that fit your needs.

Read on to learn more about creating Klient Surveys and sending them to the desired recipients.

# Prerequisites

## Required Version

This feature is available as of **Klient version 35.3.10**. However, some elements presented in this article may not be available on versions prior to **Klient v48.3**. See the **Notes for earlier Klient versions** below for more details.

## Upgrade Considerations

Users upgrading from an earlier version than **Klient v49.2** may need to enable specific field permissions in the **Survey Site Guest User** profile for newly added fields. See [Configure Klient Surveys](https://klient.force.com/customer/s/article/Configure-Klient-Surveys#ICeACAqGUE5) for full details and instructions.

## User Permissions

To create a Klient Survey, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

## Custom Settings

The following **Klient Configuration** custom setting needs to be properly set up before you can send a Klient Survey:

- **Survey Site URL:** Enter the Salesforce site URL you have configured to share Klient Surveys.

Read [Configure Klient Surveys](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys#EQZACAdieNu) for more information on Survey sites.

## Existing Data

Before creating a Survey, make sure that Klient Surveys have been properly configured by a system administrator in your environment. Read [Configure Klient Surveys](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys) for more details.

# Create a Klient Survey

In Klient, there are several custom objects that come into play in the survey process. It is important to understand how these objects interact with each other when working with surveys:

- **Klient Survey:** A grouping of Klient Survey Questions with common parameters and pertaining to the same customer experience.
- **Klient Survey Question:** A specific question that is part of a Klient Survey.
- **Klient Survey Response:** A set of Klient Survey Answers sent in one instance by a single respondent.
- **Klient Survey Answer:** An answer to a Klient Survey Question created by a respondent as part of a Klient Survey Response.
- **Klient Survey Schedule:** A group of settings that define how a specific Klient Survey is automatically sent.

​

You can create a new Klient Survey from the **Configure Survey** page, accessible in the **App Launcher**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrEWg&d=%2Fa%2F4z000000JsIa%2FlJx643D1gd11ltMMvCZFQs9f2P9gzBjd4TvFcB7WZ70&asPdf=false)

This will take you to the survey creation wizard. Here, you have two options: you can either **create a new survey** from scratch or **edit an existing survey** and save it as a new one.

​

## Create a New Survey

- On the survey creation form, go to the **New** tab.
- Type in a **Survey Title** and **Description**, then click **Next**.
- Optionally, you can choose a survey **Type**, either CSAT or NPS. This is only for tracking purposes and will not affect your options at later steps.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrEWR&d=%2Fa%2F4z000000JsIQ%2FMjPwxu9mBBq207LQ2VNaL7mBqtq.OGurca0DIfyBqrc&asPdf=false)

##

## []Add Questions

1. Click **Add New Question** to create a new Survey Question.
2. Select a **Question Type** in the list, then click **Next**.

  - **Customer Satisfaction Score (CSAT):** Get feedback on a subject based on a scale of 2 to 5 stars.
  - ** Emoji Satisfaction Score:** Get feedback on a subject based on a scale of emoji.
  - **Net Promoter Score (NPS):** Ask how likely your customer would be to recommend your services to a friend or colleague. This question can have a scale of anywhere between 2 and 10. You can also use this type for rating scale questions other than NPS.
  - **Text:** An open-ended question that the survey recipient can answer with typed text.
  - **Radio Buttons:** A multiple choice question where the survey recipient must select one option.
  - **Checkboxes:** A multiple choice question where the survey recipient must select one or several options.

3. In the text field, type your **Question** as it will appear to the respondent and click **Save**.

  - Optionally, you can choose a **Category** for tracking purposes.
  - Check the **Required** box if you want to make this question mandatory. Required questions will be marked with a red asterisk (*) in your survey.
  - For **NPS questions**, in versions 48.3 and later, you can customize the text of the **Low Label** and **High Label** so that they fit with the wording of your question.
  - For **NPS, CSAT and Emoji score questions**, specify the **Scale** that will determine the number of stars, emojis or points available to the respondent.
  - For **Radio buttons** and **Checkboxes questions**, enter multiple choice answers on a separate line in the second text field.

4. Repeat these steps to add as many questions as desired, then click **Next**.

  - You can also use the **pencil icon** to edit a question or the **trash can icon** to delete it.

!

​

## []Define the Branding

1. On the next screen, select a pre-existing logo in the drop-down menu or upload a new image to include it with your survey. Note that SVG images are not supported by most desktop and webmail systems and will not render on the survey invitation emails. Avoid using .svg files.
2. Write the desired copy in each **custom text fields**. See the table below for more details on each field.

  - ***Note:** The **Default Value** is used if the corresponding field is left blank.*

| **Field Name** | **Description** | **Character Limit** | **Default Value** |
| --- | --- | --- | --- |
| Welcome Note | The text displayed to the respondent in the survey header. | 131072 | None |
| Begin Survey Text | The text of the button that launches the survey from the email template. | 30 | Begin Survey |
| Submit Response Text | The text of the button clicked by the respondent to submit their response. | 30 | Submit Response |
| Exit Note | The text displayed in the survey header after the respondent has submitted their survey response. | 131072 | None |
| Exit Note Body Title | The title above the Exit Note Body Text. | 255 | Thank You |
| Exit Note Body Text | The text displayed to the respondent after they submit their survey response. | 255 | Response submitted successfully. |
| Already Submitted Text | The text displayed when a user launches a survey link for which a response has already been submitted. | 255 | Your response is already submitted. |

1. If desired, select the question to embed in the survey email.

  - Recipients will be able to answer this question directly from the survey email if a Visualforce email template is used. Read [Configure Klient Surveys](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys) for more information on survey email templates.
  - Only NPS and CSAT questions can be embedded in the survey email.
  - ***Note:** This feature is only available with Klient 48.3 and later versions.*

2. Click **Save Changes**.

  - ***IMPORTANT NOTE:** Your Survey settings and questions will be lost if you do not click this button! You will be able to make further changes later.*

!

​

## Edit an Existing Survey

You can also make changes to an existing survey in order to create a new one. This is particularly useful in cases where you need to create multiple variations of a given survey, or to make adjustments to an existing survey.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrEWv&d=%2Fa%2F4z000000JsIk%2F__64zSkN8uUVDTswNp3RtEkfhmy8rA15BoDMKmFVCM4&asPdf=false)

1. On the survey creation form, go to the **Select from Existing** tab.
2. Select a Klient Survey in the list and click **Next**.
3. On the next screen, review and edit the survey questions as needed. When you are done, click **Next**.

  - Refer to [Add Questions](#AddQuestions) above for more information.

4. Review the branding information on the next screen.

  - Refer to [Define the Branding](#DefineBranding) above for more information.

5. Click **Clone**, review the **Survey Title** and **Description** in the popup, then click **Create Survey**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrEX0&d=%2Fa%2F4z000000JsIp%2FTyjsOr9uV34P2.R1eFM6ZGy5OY4r7sBZphzAICfLRMU&asPdf=false)

Your new Klient Survey will be created and available to send to users from any **Klient Project** or **Account record** page.

# Related Articles

[Configure Klient Surveys](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys)

[Send a Klient Survey and Review Responses](https://krowsoftware.my.site.com/customer/s/article/Send-a-Klient-Survey-and-Review-Responses)

[Klient Survey - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Survey-Object)
