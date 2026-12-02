---
title: "Klient Survey"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXifKAG"
keywords: "survey, customer survey, nps survey, csat survey, satisfaction survey, feedback survey, questionnaire, send a survey, survey setup, welcome and exit note, survey link, distribute a survey"
---

# Klient Survey

> The Klient Survey object stores the configuration of a survey sent to your customers, including its questions and responses.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXifKAG)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [How Calculated Fields Work](#calc)
- [Buttons & Components](#buttons)
- [Related Articles](#related-articles)

# Klient Survey

The Klient Survey object stores the definition of a customer survey: its name, status, branding texts and distribution link. Its questions, configuration, schedules and the responses collected from recipients are stored in related records linked to the survey.

The API name of this object is `Krow__Survey__c`.

---

# Good to Know

- Four objects are linked to a Klient Survey. Klient Survey Configuration, Klient Survey Question and Klient Survey Response are child records (master-detail), so they are deleted with the survey. Klient Survey Schedule is linked by a required lookup, and a survey that still has schedules cannot be deleted.
- **Deleting a survey (Salesforce Classic):** when you click Delete, Klient PSA checks the survey first. If it has responses or survey schedules, it is not deleted but set to Inactive after you confirm. Only a survey with no responses and no schedules is actually deleted — see [How Calculated Fields Work](#calc-status).
- **Sharing a survey:** the Survey Distribution URL is a public link built from the Survey Site URL setting in Klient Configuration — see [How Calculated Fields Work](#calc-url).

---

# Data Model

The following child objects are related to this object:

| **Child Object** | **API Name** | **Relationship** |
| --- | --- | --- |
| Klient Survey Schedule | `Krow__Klient_Survey_Schedule__c` | Lookup (required). A survey that still has schedules cannot be deleted. |
| Klient Survey Configuration | `Krow__Survey_Configuration__c` | Master-Detail |
| Klient Survey Question | `Krow__Survey_Question__c` | Master-Detail |
| Klient Survey Response | `Krow__Survey_Response__c` | Master-Detail |

The survey also points to one Klient Survey Question through the **Question Embedded In Email** field: the question shown directly in the survey email.

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Survey Name | Text(80) | The name of the survey, entered in the Survey Builder. It is used as the survey title in survey invitation emails and on the public survey landing page reached from the Survey Distribution URL. |
| `Krow__Description__c` | Description | Long Text Area(131072) | An internal description of the survey’s purpose, entered in the Survey Builder. It is shown in the Survey Builder’s list of surveys and is not shown to respondents. |
| `Krow__DocumentId__c` | DocumentId | Text(255) | Stores the ID of the logo image uploaded in the Survey Builder. Klient PSA fills it when you upload a logo; the logo is then shown at the top of survey invitation emails and on the survey pages respondents see. Do not edit it by hand. |
| `Krow__Exit_Note__c` | Exit Note | Rich Text Area(131072) | Rich text shown in the survey header after the respondent has submitted their response, and again if they reopen a survey link they have already completed. Entered in the Survey Builder. |
| `Krow__Welcome_Note__c` | Welcome Note | Rich Text Area(131072) | Rich text welcome shown in the survey header, on the distribution-link landing page and in invitation emails. It is copied onto each Klient Survey Response when sent, so later edits do not change invitations already sent. |
| `Krow__Total_Question__c` | Total Question | Roll-Up Summary (COUNT Klient Survey Question) | The number of questions on this survey, counted automatically from its Klient Survey Question records.<br>⚙ **Roll-up: count of Klient Survey Questions** — [How it works](#calc-counts) |
| `Krow__Survey_Type__c` | Survey Type | Picklist | Classifies the survey as CSAT (customer satisfaction) or NPS (Net Promoter Score); it can be left blank. Used for reporting only (the packaged NPS Survey Response report shows NPS surveys) and does not change how the survey behaves. |
| `Krow__Survey_View_Count__c` | Survey View Count | Roll-Up Summary (SUM Klient Survey Response) | How many times respondents opened this survey before completing their response, added up across all its responses. Reopening a completed response does not count.<br>⚙ **Roll-up: sum of Survey View Count on Klient Survey Responses** — [How it works](#calc-counts) |
| `Krow__Already_Submitted_Text__c` | Already Submitted Text | Text(255) | Message shown when a respondent opens a survey link for which a response has already been submitted. Defaults to "Your response is already submitted." and is used if the field is blank. Max 255 characters. |
| `Krow__Begin_Survey_Text__c` | Begin Survey Text | Text(30) | The label of the button in the survey invitation email that opens the survey. Defaults to "Begin Survey", which is also used if the field is blank. Max 30 characters. |
| `Krow__Exit_Note_Body_Text__c` | Exit Note Body Text | Text(255) | Message shown to the respondent after they submit their response, under the Exit Note Body Title. Defaults to "Response submitted successfully.", which is also used if the field is blank. Max 255 characters. |
| `Krow__Exit_Note_Body_Title__c` | Exit Note Body Title | Text(255) | Title shown above the Exit Note Body Text after the respondent submits their response. Defaults to "Thank You", which is also used if the field is blank. Max 255 characters. |
| `Krow__Submit_Response_Text__c` | Submit Response Text | Text(30) | The label of the button respondents click to submit their survey response. Defaults to "Submit Response", which is also used if the field is blank. Max 30 characters. |
| `Krow__Survey_Distribution_URL__c` | Survey Distribution URL | Text(255) | Public link to share the survey by email, on a website or in any channel. Rebuilt on every Survey Builder save; stays empty while the Survey Site URL setting in Klient Configuration is blank.<br>⚙ **Calculated on save when the Survey Site URL setting in Klient Configuration is filled** — [How it works](#calc-url) |
| **Status & Approval** |  |  |  |
| `Krow__Status__c` | Status | Picklist | Whether the survey can be sent: Active or Inactive (default Inactive). Every Survey Builder save sets it to Active, even an Inactive one. Only Active surveys can be picked on the Send Survey page and in the Survey Scheduler, and only they get a link from Generate Distribution URL. In Salesforce Classic, deleting a survey with responses or schedules sets it to Inactive instead. Inactive does not stop existing schedules or links already sent.<br>⚙ **Setting: controls which surveys can be sent and scheduled; Active after each Survey Builder save** — [How it works](#calc-status) |
| **Relationships** |  |  |  |
| `Krow__Question_Embedded_In_Email__c` | Question Embedded In Email | Lookup(Survey Question) | The question respondents can answer straight from the survey email. Pick it in the Survey Builder with ’Embed the following question directly in the email’; only CSAT, NPS, Picklist and Emoji questions qualify. It needs a Visualforce email template with the survey component: sending or scheduling with such a template while this is blank shows an error. The embedded question cannot be deleted in the Survey Builder until another is chosen. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | Text | Unique Salesforce identifier of the survey, set automatically when the record is created. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the survey. Defaults to the person who created it. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the survey is in the Recycle Bin. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The survey record’s currency. Only present in orgs with multiple currencies turned on; Klient PSA surveys do not use it. |
| `CreatedDate` | Created Date | Date/Time | When the survey was created. Set by Salesforce. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the survey. Set by Salesforce. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When the survey was last changed. Set by Salesforce. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the survey. Set by Salesforce. |
| `SystemModstamp` | System Modstamp | Date/Time | When the record was last changed by a user or an automated process. Set by Salesforce. |
| `LastViewedDate` | Last Viewed Date | Date/Time | When the current user last opened this survey’s record page. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | When the current user last opened or referenced this survey, for example from a related record. |

# How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in or controlled by Klient PSA. The two counts cannot be typed into, and the Survey Distribution URL is rebuilt on every Survey Builder save, so a value typed into it does not last.

### 1. Total Question and Survey View Count

Both are roll-up summaries that update as soon as the related records change.

| **Field** | **Adds up** | **Counts** |
| --- | --- | --- |
| Total Question | Number of Klient Survey Question records on the survey | Every question, no filter |
| Survey View Count | The Survey View Count of every Klient Survey Response on the survey | Each opening of the survey page while the response is not yet Completed |

**Example.** A survey has one NPS question and two text questions: Total Question = **3**. Remove one text question in the Survey Builder and save: Total Question = **2**.

**Example.** Response A was opened 3 times, response B once, and response C twice before it was completed and once more afterwards. Survey View Count = 3 + 1 + 2 = **6** — the opening after completion does not count.

### 2. Survey Distribution URL

- **On every Survey Builder save**, Klient PSA sets the link to the **Survey Site URL** from Klient Configuration followed by `?sid=` and an encoded survey ID, replacing any previous value. If Survey Site URL is blank, nothing is written.
- **Generate Distribution URL** (list view button) fills the link for every Active survey whose Survey Distribution URL is blank. It skips surveys that already have a link and Inactive surveys.
- **Opening the link** shows a landing page with the Survey Name, logo and Welcome Note. The respondent enters an email address, and Klient PSA creates a new draft Klient Survey Response (link type Distribution Link) or resumes their existing draft.

**Example.** Survey Site URL = `https://acme.my.site.com/survey`. Saving a survey in the Survey Builder gives Survey Distribution URL = `https://acme.my.site.com/survey?sid=<encoded id>`.

**Example.** Four surveys: 2 Active with no link, 1 Active with a link, 1 Inactive with no link. Clicking Generate Distribution URL fills the link on **2** surveys; the other 2 are left unchanged.

### 3. Status

| **Status** | **Send Survey page and Survey Scheduler** | **Generate Distribution URL** |
| --- | --- | --- |
| Active | Offered in the survey picker | Link filled if blank |
| Inactive | Left out of the survey picker | Skipped |

- **How it is set:** the default is Inactive, but every save in the Survey Builder, for a new or an existing survey, sets Status to Active.
- **Delete (Salesforce Classic):** a survey with any Klient Survey Responses or Klient Survey Schedules is set to Inactive instead of being deleted, after you confirm. It is deleted only when it has neither.
- **What Inactive does not do:** Status is not checked when an existing schedule sends, when an invitation is resent or when a respondent opens a survey link. Making a survey Inactive does not by itself stop existing schedules or links already sent.

**Example.** A survey has 12 responses. An admin clicks Delete: the survey is kept and its Status becomes Inactive, so it disappears from the Send Survey and Survey Scheduler pickers. If the admin later opens it in the Survey Builder and saves, Status goes back to Active.

---

# Buttons & Components

| **Button / Link** | **Description** |
| --- | --- |
| Generate Distribution URL | A list view button. It fills in the Survey Distribution URL field for every Active survey that does not have one yet, using the Survey Site URL set in Klient Configuration. It does not act only on the records you tick: it covers all Active surveys with an empty link, and it does not replace a link that already exists. If the Survey Site URL is not configured, or you cannot edit the Survey Distribution URL field, nothing changes and you are returned to the survey list. The button is not on the list view by default; an administrator adds it to the Klient Survey list view layout. |
| Delete | In Salesforce Classic, Delete opens a check before anything is removed. If the survey has responses or survey schedules, it is set to Inactive instead of being deleted. If it has neither, it is deleted. Either way you confirm with OK first. |
| Configure Survey | The Configure Survey tab opens the Survey Builder, where you create a survey and set up its questions and texts. |

---

# Related Articles

[Klient Survey Question](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-question-object-reference&tab=helparticle)
[Klient Survey Response](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-response-object-reference&tab=helparticle)
