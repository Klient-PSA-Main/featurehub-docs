---
title: "Configure Klient Surveys"
type: "Help Article"
feature: ""
category: ""
published: "2024-05-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PxhyCAC"
keywords: ""
---

# Configure Klient Surveys

> Follow these steps to configure your Klient environment in order to create and send surveys to your users.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PxhyCAC)*

---

##### Table Of Contents

- [Overview](#ICeACAAyo0Z)
- [Prerequisites](#ICeACAe7HrW)

  - [Required Version](#ICeACATl4LY)
  - [Upgrade Considerations](#ICeACAqGUE5)
  - [User Permissions](#ICeACAbv7pS)

- [Configuration](#ICeACA5Ttxv)

  - [Step 1: Add Question Types to the Survey Question Object](#ICeACAwle7V)
  - [Step 2: Edit Page Layouts](#ICeACATRIp5)
  - [Step 3: Add the Send Survey Button to record pages](#ICeACAMcdHG)

    - [From the Lightning Record Page Builder](#ICeACAD8nOM)
    - [From the Page Layout Editor](#ICeACAbRFDQ)

  - [Step 4: Set Up a Site for Surveys](#ICeACA56AgM)
  - [Step 5: Configure the Survey Site Guest User Profile ](#ICeACAMlqIM)

    - [Object Permissions](#ICeACA3S0ea)
    - [Field Permissions](#ICeACA3ntcZ)

  - [Step 6: Create Survey Email Templates](#ICeACANdFC2)

    - [Template Types](#ICeACAJYert)
    - [Navigation](#ICeACAIqGKQ)
    - [Create a Text Email Template](#ICeACAcKTLM)

      - [Merge-Type email templates](#ICeACA7b4rQ)
      - [Token-type email templates](#ICeACAKvAL2)

    - [Create a Template](#ICeACA9MZst)
    - [Create a Visualforce Email Template](#ICeACATAHcP)

      - [Option 1: Clone an Existing Template](#ICeACASWd2g)
      - [Option 2: Create a New Template](#ICeACASkime)
      - [Edit a Template](#ICeACA4sP34)
      - [Tips and tricks](#ICeACAzhC6B)

    - [Related Articles](#ICeACA82osJ)

---

# Configure Klient Surveys

# Overview

Gathering feedback is a crucial part of customer service. It helps you understand what you are doing right, determine how you could improve, and identify gaps in your offering. After all, the best way to know what your customers think is to ask them!

In Klient, you can create **Surveys** to track the performance of your services, thus keeping a finger on the pulse of your business. But before users can create and send surveys from your Klient environment, you need to go through a few simple configuration steps. Follow the instructions in this article to get started.

  -
  -

# Prerequisites

## Required Version

This feature is available as of **Klient version 35.3.10**. However, some elements presented in this article may not be available on earlier Klient versions. See the **Notes for earlier Klient versions** below for more details.

  -
  -

## Upgrade Considerations

Users upgrading to a newer Klient version may need to enable specific field permissions in the **Survey Site Guest User** profile for newly added fields. The list below details relevant new fields and the Klient version in which they were added. If you are upgrading from an earlier version than the one indicated, we strongly recommend that you review the field permissions.

| **Klient Version** | **Object** | **Field** | **Read** | **Edit** |
| --- | --- | --- | --- | --- |
| 48.3 | Klient Survey Question | High Label | X |  |
| Klient Survey Question | Low Label | X |  |  |
| 49.2 | Klient Survey | Already Submitted Text | X | X |
| Klient Survey | Begin Survey Text | X | X |  |
| Klient Survey | Exit Note Body Text | X | X |  |
| Klient Survey | Exit Note Body Title | X | X |  |
| Klient Survey | Submit Response Text | X | X |  |

See [Permissions](#Permissions) below for further details and permission settings.

  -
  -
  -

## User Permissions

To configure Klient Surveys for your environment, you need a **System Administrator** profile.

  -
  -

# Configuration

To make the survey creation process as seamless as possible for your users, you must first configure a few things in your environment:

    1. [**Add question types to the Survey Question object:**](#Step1) Some picklist items need to be added to the Question Type field.
    2. [**Edit Page Layouts:**](#Step2) Make sure that all necessary fields are displayed on the page layouts of specific objects related to surveys.
    3. [**Add the Send Survey button to record pages:**](#Step3) Users can click the Send Survey button to quickly send a Klient Survey.
    4. [**Set up a site for Surveys:**](#Step4) Your Survey site is where respondents will go to fill out the survey and submit their responses.
    5. [**Configure the guest user profile for survey respondents:**](#Step5) You need to make sure that your Survey site is publicly accessible to users.
    6. [**Create survey email templates:**](#Step6) Design templates that your users can use when sending out Klient Surveys.

​

## []Step 1: Add Question Types to the Survey Question Object

In a Survey Question, the **Question Type** picklist is used to determine the expected format of the answer to the question. If you initially installed Klient v50.4 or earlier, some options could be missing from that list. To offer your users a complete experience, verify that all available question types are listed:

    1. Navigate to **Setup > Object Manager > Klient Survey Question > Fields and Relationships > Question Type**.
    2. Look under **Values** and verify that all the following options are present:

      - `CSAT`
      - `Emoji```
      - ```NPS`
      - `Text`
      - `Picklist`
      - `MultiPicklist`

    3. If nothing is missing, you may proceed to the [next configuration step](#Step2). Otherwise, click **New** to add the necessary value(s).![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKq4&d=%2Fa%2F4z000000JsKW%2FIoZGI68FyyGvrnVjAdTVXN4ovGnpKhmNd8i.3.OP_7o&asPdf=false)

    1. In the **Question Type** text field, type any missing value from the list below on a separate line.

      - Your input must match these labels exactly, including spaces and capitalization.

    2. Click **Save**.

​

## []Step 2: Edit Page Layouts

In order to view and edit all relevant information on your surveys’ detailed pages, you should make sure that the appropriate fields appear on record page layouts. The fields available out of the box may vary based on the Klient version used for your initial installation.

Here are the objects for which you should verify the page layouts. Click on each object’s name to learn more about its respective fields:

    - [Klient Survey](https://krowsoftware.my.site.com/customer/s/article/Klient-Survey-Object#KXEACA6lWyX)
    - [Klient Survey Question](https://krowsoftware.my.site.com/customer/s/article/Klient-Survey-Question#faPACAgwonB)
    - [Klient Survey Response](https://krowsoftware.my.site.com/customer/s/article/Klient-Survey-Response-Object#HOZACAkY45S)
    - [Klient Survey Answer](https://krowsoftware.my.site.com/customer/s/article/Klient-Survey-Answer-Object#dKLACAqFSk5)

Follow these steps for each object in the list above:

    1. Navigate to **Setup > Object Manager > [Object name] > Page Layouts**.
    2. Select the appropriate page layout in the list.
    3. Scroll down to the **[Object name] Detail** section.
    4. Verify the fields under **Information**. As needed, drag and drop fields from the top of the page to the desired position in the layout.
    5. Click **Save**.

![83FEBC60-C144-4D72-B871-28F5657A9C2F.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKq9&d=%2Fa%2F4z000000JsKb%2FsuoJ.X7NMEnZlytevCr0ki2m8dC8avlOW3rPEUvHI1c&asPdf=false)

​

​

## []Step 3: Add the Send Survey Button to record pages

With the **Send Survey** button, users can send an existing survey to selected Contacts from the Account or Project record page. In order to make this button accessible when viewing account and project records, you need to add it to these records’ respective pages.

​

> **Note:** In later Klient versions, the button is already added to the **Klient Project** record pageout of the box, but you will always need to add it to the **Account** record page.

​

There are different ways to perform this configuration, depending on your environment’s configuration. If you have enabled Dynamic Actions on your Lightning pages, you must add the **Send Survey** button from the **Lightning Record Page**.

**Dynamic Actions** are a Salesforce Lightning feature that allows you to add various actions directly to your Lightning record pages. To learn more about Dynamic Actions, refer to the [Salesforce Support Site](https://help.salesforce.com/s/articleView?id=sf.lightning_app_builder_create_dynamic_action.htm&type=5). If you don’t want to enable Dynamic Actions, simply add the Send Survey button using the **Page LayoutEditor**.

​

### From the Lightning Record Page Builder

    1. Navigate to any **Account record page** in your org.
    2. Click the **gear icon** in the top right corner and select **Edit Page**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKqE&d=%2Fa%2F4z000000JsKg%2FQsh6z2RBYOifTCm6Smj0GKJ5e_DenUVDs0SaQ.YbGsY&asPdf=false)

​

    1. You will be taken to the **Lightning App Builder**. Click the **Highlights Panel** (top section of the page) to display options.
    2. If you have not enabled Dynamic Actions on your Account Record Page, click **Upgrade Now** in the right side panel.

      - If you don’t want to upgrade to Dynamic Actions, refer to the instructions for the [Page Layout Editor](https://klient.quip.com/FOhXAwEtTxKd/Configure-Klient-Surveys#temp:C:BZN8590078780f9471fbb00950ba) below.
      - If you see a list of buttons and actions in the right side panel, it means that you have already upgraded; you may skip to the next step.

    3. Scroll to the bottom of the action list and click **Add Action**.
    4. Type `Send Survey` in the search box to find the button, select it, then click **Done**.
    5. Click **Save** in the top right corner.

![Image](https://krowsoftware.file.force.com/sfc/dist/version/renditionDownload?rendition=ORIGINAL_Gif&versionId=0684z00000VrL5p&operationContext=DELIVERY&contentId=05T4z00001aAOcG&page=0&d=/a/4z000000JsLe/mB8LSJmQuBq5KdzIeEML_U_p.USSTLgw7iw4OOibIRU&oid=00D1a000000ZDhf&dpt=null&viewId=)

​

### From the Page Layout Editor

    1. Navigate to **Setup > Object Manager > Account > Page Layouts**.
    2. Select the appropriate page layout in the list.
    3. In the top section of the page, click on **Buttons**.
    4. Drag and drop the **Send Survey** button under **Custom Buttons**.
    5. Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKqO&d=%2Fa%2F4z000000JsKq%2FNyr1cwMEh_8RjTPOVW44kecWQ9RxNBVKxV02NOBPhFc&asPdf=false)

If you do not see the **Send Survey** button in the **Klient Project** toolbar, you can follow the steps of either method described above to add it to the **Klient Project **record page.

​

## []Step 4: Set Up a Site for Surveys

The next configuration step you need to perform is to create a **Salesforce site**, which is a website that is created, hosted, and managed within your Salesforce environment to serve a specific purpose – in this case, hosting your survey content. It is on this site that recipients can access surveys and submit their responses.

Survey sites are not indexed, meaning they cannot be found by search engines. Moreover, they use the information stored in a Klient Survey record to display content. This means that a survey site will appear empty if you do not access it using the URL from the Klient Survey Response record.

Here is how to set up a Salesforce site for surveys:

    1. Navigate to **Setup > Sites**.
    2. Scroll down to the **Sites** section and click **New**.
    3. Under **Site Label**, enter the name of the site as it will appear in the user interface.
    4. Under **Default Web Address**, enter the name you wish to use in the URL path for this website.
    5. Click the lookup icon next to **Active Site Home page** and select **Survey**.
    6. Click **Save**.
    7. Back on the Sites page, click **Activate** next to the site you just created.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKqT&d=%2Fa%2F4z000000JsKv%2Fa6oQ0cMDue95k5O7SkEWbcdx41dTVtHwEmTmym3IzOI&asPdf=false)

> **Note:** Once your site is activated, take note of its URL as you will need it for the next step.

​

For more information about creating and configuring sites, read [Setting Up Salesforce Sites](https://help.salesforce.com/s/articleView?id=sf.sites_setup_overview.htm&type=5) on the Salesforce support site.​

Now, you must add your newly created Survey Site to your Klient configuration:

    1. Navigate to **Setup > Custom Settings > Klient Configuration > Manage > Edit**.
    2. Scroll down to **Survey Site URL** and enter the URL of the Survey site you created in the previous step.
    3. Click **Save**.

​

## []Step 5: Configure the Survey Site Guest User Profile

> **Note:** The instructions in this section are designed for Salesforce’s **Classic Profile User Interface**. Some elements presented in this section may appear differently to users who have enabled the **Enhanced Profile User Interface**. However, all steps can be achieved from both interfaces. [Click here](https://help.salesforce.com/s/articleView?id=sf.users_profiles_about_enhanced_ui.htm&type=5) for more information on switching between interfaces.

​

When your survey site is ready, you must give a Klient PSA license to the Survey Site Guest User profile. This will ensure that users who are not logged into your environment can interact with your Survey site to view questions and submit their answers.

    1. Navigate to **Setup > Sites**.
    2. Click on the name of your survey site in the list.
    3. Click **Public Access Settings**, then on the next screen, click **View Users**.

      - ***Note:** The Public Access Settings button is labeled **Assigned Users** when the **Enhanced Profile User Interface** is enabled.*

    4. Click on **Site Guest User, Survey** to view details.
    5. Scroll down to the **Managed Packages** section, click **Assign Licenses,** and select **Klient PSA**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKqd&d=%2Fa%2F4z000000JsL0%2FKUfuUM3edoRMtR.gl5TpvbCq0KpjLgMmrgYVHib0K_c&asPdf=false)

​

### []Permissions

  - Next, you need to assign the proper object permissions to the Survey Site Guest User profile.

> **Note:** On **Klient v49.2.2** and earlier, you need to assign the permissions individually. Read [Configure Permissions for Guest Users](https://klient.force.com/customer/s/article/Configure-Permissions-for-Guest-Users-Klient-v49-2-2-and-earlier) for full details.
If you are using **Klient v49.3 or later**, simply assign the **Klient Guest User** permission set to the user profile you just created:

    1. Navigate to **Setup > Permission Sets**.
    2. Click on **Klient Guest User** in the list,
    3. On the next screen, click **Manage Assignments**., then click the **Add Assignment** button.
    4. Select the **Survey Site Guest User** in the list, then click **Next**.
    5. Make sure that **No expiration date** is selected, then click **Assign**.
    6. Click **Done**.

  -

## []Step 6: Create Survey Email Templates

In Klient, survey invitations are sent by **email**. Users receive a message containing a link to your Survey Site, where they can submit their responses. With this in mind, you need to create an email template in order to facilitate your survey-sending efforts.

Klient offers some default templates with a generic message inviting users to fill out the survey, but you can customize your messaging to fit your brand’s tone and image.

It is recommended to include at least the following information in survey email templates:

    - The name of the email recipient (**Contact Name**)
    - A short message asking the user to provide feedback (you can use the Klient Survey’s **Welcome Note** here)
    - A link to the survey (the **Response URL** field of the Klient Survey Response record)
    - Your organization’s name, logo, and other brand information

There are easy ways to incorporate this information into your templates; we will look at them later in this article.

  -
  -

### Template Types

There are different types of email templates available to you in Salesforce:

    - **Text:** A basic, text-only template. While text templates offer minimal formatting options, they support merge-type or token-type variables. See [Create a Text Email Template](#CreateTextEmailTemplate) for more details.
    - **HTML:** A simplified HTML template that uses your organization’s [Letterhead](https://help.salesforce.com/s/articleView?id=sf.creating_letterheads.htm&type=5) and predefined layouts for you to build upon.
    - **Custom:** A fully customizable HTML template that you can build from scratch.

      - Klient offers a default Custom template named **Sample Survey Email Template** that you can use as a basis to create your own.

    - **Visualforce:** A dynamic template format that takes full advantage of the Visualforce programming language in the context of a Salesforce environment. See [Create a Visualforce Email Template](#CreateVisualForceEmailTemplate) for more details.

      - You should use this template type if you plan on embedding a survey question directly in the email (available in **Klient version 48.3** and later).
      - As of **version 48.3**, Klient offers a default Visualforce template named **Sample Survey Email Template - with embedded question** that you can use as a basis to create your own.

For additional information about each template type, read [Types of Classic Email Templates](https://help.salesforce.com/s/articleView?id=sf.email_templates_classic_types.htm&type=5) on the Salesforce Support site.

  -

###

  -

### Navigation

There are two ways to create an email template: you can either start from scratch or create a copy of an existing template. Whichever method you choose, you need to navigate to **Setup > Classic Email Templates**, then select the desired folder:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKqn&d=%2Fa%2F4z000000JsLA%2FBiXWfF5Q82.NGQTz9maMuZuDynTL4vB4mUGZZ9muZJQ&asPdf=false)

  -
  -

If you wish to create a new template from scratch, click the **New Template** button. To clone an existing template, click its name in the list, then click **Clone** on the next screen.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKqs&d=%2Fa%2F4z000000JsLF%2FsUpZLTqetyvTMqIk69wXYm5l1REZ.YsnmFhxlQuRYEg&asPdf=false)

​

### []Create a Text Email Template

Before continuing to the next step, let’s look into the two types of variables in templates: **merge-type** and **token-type**. Variables are handled differently in the email’s body depending on the type you choose.

It is important to note that, as of Klient v39.2, email templates that use both merge and token-type variables are no longer supported. You must choose one of the two formats and stick to it in each email template you create.

​

> **Note for earlier Klient versions: **If you initially installed Klient on a version prior to 39.2, some predefined email templates sing the two variable types may still exist in your org. We strongly recommend checking the default **Survey Email Template** located in the **Project Surveys** folder and updating the variables of your existing templates as required.

####

  -
  -
  -

#### []Merge-Type email templates

**Merge-type email templates** allow you to pull the information from the field of a particular object record and use it in your email as a variable. For example, you could use a merge variable to include the Contact’s first name in your email template. If your initial install was on Klient version 48.3 or later, a default merge-type template named **Sample Survey Email Template** is available out of the box.

​

> **Note:** You can only send merge-type email templates if your sending list includes at least one Contact. If you want to send your survey to specific email addresses without selecting any Contacts, then you must use a [Token-type email template](#TokenTypeEmailTemplates).

​

You can include a wide array of merge variables from various objects in the email body. However, keep in mind that not all objects can be used in a survey email. You can safely work with merge fields from the objects below. Other objects may not return any data.

    - Survey Response
    - Survey
    - Contact
    - Account (associated with the Contact to whom the email is sent)
    - User (for the sending user)

Always test your survey invitation email template by sending a survey to a trusted contact who will let you confirm the output of the merge variables before you start using it with your business contacts.

Here is how to create a merge variable:

    1. In the header above step 2 of the email template creation process, select the object record that you would like to reference from the **Select Field Type** drop-down menu.
    2. Select the desired field in the **Select Field** drop-down menu.
    3. Copy the merge variable that appears under **Copy Merge Field Value** in the body of your email and use it as a placeholder for the information stored in those object records.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKqx&d=%2Fa%2F4z000000JsLK%2FHIxxKC9Gt5KdlBP34n.74kUPWIdm6aSOecYtsEru29M&asPdf=false)

In the example illustrated above, if you were using this template to send an email to a Contact whose first name is Roxanne, then the Email Body would read **“Hi Roxanne!”**.

  -
  -
  -

#### []Token-type email templates

You may prefer using a **token-type email template**, which uses a set of hard-coded tokens to include variables. Token variables are easier to work with, but they offer more limited options compared to merge variables. Available tokens are listed in the table below. Simply copy-paste the value from the **Token** column into your email body.

​

| **Token** | **Description** |
| --- | --- |
| [SurveyTitle] | The name of the survey. |
| [ContactName] | The first name of the Contact to whom the email is sent.<br>**Note:** If you send the email by typing an email address instead of selecting a Contact record, this token will display nothing. |
| [ProjectName] | The name of the Klient Project related to the Klient Survey, if any. |
| [WelcomeMessage] | The text from the Survey record's Welcome Message field. |
| [UserName] | The first name of the User sending the email. |
| [Logo] | The Logo of the Survey record. |
| [link] | The URL of the Survey Response related to the Survey and Contact records. |

###

  -
  -

### Create a Template

    1. Select a **Folder** and enter an **Email Template Name**.

      - If you are creating a merge-type email template, we suggest including `Merge Type` in the name.
      - If you are creating a token-type email template, we suggest including `Token Type` in the name.

    2. Enter a **Subject** line and type the **Email Body**.

      - Remember to use only one type of variable in your email body, either merge or token variables, but not both!

    3. Click **Save**.

​

Follow these steps again to create as many templates as you need to cover all your survey use cases.

  -
  -

### []Create a Visualforce Email Template

Visualforce email templates offer certain benefits, namely the ability to embed a question directly into the email, which simplifies the process for survey recipients. Klient v48.3 and later versions offer a sample template named **Sample Survey Email Template - with embedded question**. We recommend you to make a copy of this template and customize it as you need, but if you are familiar with the Visualforce programming language, you can also create your own template from scratch.

  -
  -

#### Option 1: Clone an Existing Template

Before cloning Klient’s sample Visualforce email template in order to use it as a foundation for your own work, you need to make a few edits:

    1. Navigate to **Setup > Classic Email Templates**.
    2. In the template list, select **Sample Survey Email Template - with embedded question**.
    3. Scroll down to the **Email Template** section and click **Edit Template**.
    4. On **line 39**, remove the initial `<!--` characters and the final `-->` to uncomment the line.
    5. On **line 40**, add `<!--` at the beginning and `-->` at the end to mark the line as a comment.
    6. Click **Save**.
    7. On the next screen, click **Clone**.
    8. Edit the **Email Template Name** and the corresponding **Template Unique Name**.
    9. Click **Save**.

A duplicate of the sample template will be created, ready to be edited. Move on to [Edit a Template](#EditTemplate) below for further instructions.

####

  -
  -

#### Option 2: Create a New Template

If you are familiar with the Visualforce programming language, you can also create your own template by following the steps below:

    1. Navigate to **Setup > Classic Email Templates**.
    2. Click the **New Template** button.
    3. Select the **Visualforce** and click **Next**.
    4. Select a **Folder** and enter an **Email Template Name**.
    5. Scroll down to **Visualforce Information** and enter an **Email Subject** line.
    6. In the **Recipient Type** drop-down menu, select **Contact**.
    7. In the **Related To Type** drop-down menu, select **Krow__Survey_Response__c**.
    8. Click **Save**.

!

​

#### []Edit a Template

Once your new template has been created, you will be taken to its detailed page. From there, scroll down to the **Email Template** section and click **Edit Template**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKrH&d=%2Fa%2F4z000000JsLU%2FUtYGcfyuWbRy81oOXMxYCo38EoHV80ZQnj26kMqjwSc&asPdf=false)

  -
  -

On the next page, customize your template in the **Email Content** tab.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrKrM&d=%2Fa%2F4z000000JsLZ%2FmIHtdiBlc_7Ku7opS0mmtjlzsNqXkCmGJH6OwmL0pEA&asPdf=false)

​

New templates are created with a very basic plain text message. You can add your own custom messaging and HTML layout, and even include merge variables (see [Merge-Type email templates](#MergeTypeEmailTemplates) above for more details).

Do not forget to click **Save** once your email template is completed!

  -
  -

#### Tips and tricks

To include in your email the embedded question (as defined in the **Configure Survey** interface), add the following line in your code:

`<c:SurveyComponent responseId="{!relatedTo.Id}" questionId="{!relatedTo.Survey__r.Question_Embedded_In_Email__c}"/>`

​

If you use any object relationship name or field name in your email template, you must append the namespace before the object or field name. For example: `{!relatedTo.Krow__Survey__r.Krow__Welcome_Note__c}`

​

For more information, read [Visualforce Email Templates in Salesforce Classic](https://help.salesforce.com/s/articleView?id=sf.email_templates_vf_parent.htm&type=5) on the Salesforce support site.

​

# Related Articles

[Create a Klient Survey](https://krowsoftware.my.site.com/customer/s/article/Create-a-Klient-Survey)

[Send a Klient Survey and Review Responses](https://krowsoftware.my.site.com/customer/s/article/Send-a-Klient-Survey-and-Review-Responses)

[Klient Survey - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Survey-Object)
