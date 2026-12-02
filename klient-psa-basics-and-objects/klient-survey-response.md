---
title: "Klient Survey Response"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXkHKAW"
keywords: "survey submission, respondent, who answered the survey, feedback response, one recipient's answers, nps response, csat response, survey result per person, completed survey, customer feedback entry"
---

# Klient Survey Response

> A Klient Survey Response is created for each survey recipient to store data about their response and related answers.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXkHKAW)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [How Calculated Fields Work](#calc)
- [Buttons & Components](#buttons)
- [Related Articles](#related-articles)

# Klient Survey Response

A Klient Survey Response is created for each survey recipient and stores the data about their submission. The individual answers they gave are held in the related Klient Survey Answers records.

The API name of this object is `Krow__Survey_Response__c`.

---

# Good to Know

- This is a detail record in a master-detail relationship with **Klient Survey**; it inherits sharing and ownership from its parent and is deleted with it.
- The record name (Survey Response ID) is system-generated as an auto-number in the format SR-000.
- It is the parent of 1 related child object: Klient Survey Answers.
- The Account, Contact, Klient Project, Project Owner, Klient Survey Schedule and Scheduled Klient Survey fields are optional lookups; if the linked record is deleted, the field is simply cleared and the survey response is kept.

---

# Data Model

The following child objects are related to this object:

| **Child Object** | **API Name** |
| --- | --- |
| Klient Survey Answers | `Krow__Survey_Question_Response__c` |

This object is related to the following parent objects:

| **Parent Object** | **API Name** | **Relationship** |
| --- | --- | --- |
| Klient Survey | `Krow__Survey__c` | Master-detail (Survey) |
| Account | `Account` | Lookup (Account) |
| Contact | `Contact` | Lookup (Contact) |
| Klient Project | `Krow__Project__c` | Lookup (Klient Project) |
| User | `User` | Lookup (Project Owner) |
| Klient Survey Schedule | `Krow__Klient_Survey_Schedule__c` | Lookup (Klient Survey Schedule) |
| Klient Survey Schedule Dates | `Krow__Scheduled_Klient_Survey__c` | Lookup (Scheduled Klient Survey) |

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Survey Response ID | Auto Number | Unique reference Salesforce assigns when the response is created, in the format SR-001, SR-002 and so on. It cannot be edited. |
| `Krow__Email__c` | Email | Email | Address the invitation went to: the contact’s email at the time of sending, a typed-in address, or the address entered on a distribution link. It does not follow later changes to the contact.<br>⚙ **Set automatically when the survey is sent or started** — [How it works](#calc-send) |
| `Krow__UID__c` | UID | Text(255) | Not used by Klient PSA. |
| `Krow__Contact_Name__c` | Contact Name | Text(255) | Contact’s name, used for the [ContactName] placeholder in the email. Blank for typed-in addresses and distribution links; not updated if the contact is renamed.<br>⚙ **Copied from the Contact when the survey is sent** — [How it works](#calc-send) |
| `Krow__Logo_URL__c` | Logo URL | URL | Link to the logo image shown in the invitation email (also available as the [logo] placeholder). Blank when the Klient Survey has no logo.<br>⚙ **Set from the survey’s logo when the survey is sent** — [How it works](#calc-send) |
| `Krow__Project_Name__c` | Project Name | Text(255) | Project name used for the [ProjectName] placeholder in the email. Not updated if the project is renamed; blank when no project was involved.<br>⚙ **Copied from the project when the survey is sent** — [How it works](#calc-send) |
| `Krow__Response_URL__c` | Response URL | URL | The recipient’s personal survey link, inserted in the email through the [link] placeholder. Anyone with the link can answer as this recipient, so do not share it.<br>⚙ **Generated when the survey invitation is sent** — [How it works](#calc-link) |
| `Krow__Survey_Name__c` | Survey Name | Text(255) | Survey name used for the [SurveyTitle] placeholder in the email. Not updated if the survey is renamed later.<br>⚙ **Copied from the Klient Survey when the survey is sent** — [How it works](#calc-send) |
| `Krow__User_Name__c` | User Name | Text(255) | Name of the user who sent the invitation (for scheduled surveys, the user the scheduled job runs as).<br>⚙ **Set to the sending user’s name when the survey is sent** — [How it works](#calc-send) |
| `Krow__Welcome_Note__c` | Welcome Note | Rich Text Area | Copy of the survey’s Welcome Note used for the [WelcomeMessage] placeholder in the email. Editing the survey later does not change responses already sent.<br>⚙ **Copied from the Klient Survey when the survey is sent** — [How it works](#calc-send) |
| `Krow__Email_Template__c` | Email Template | Text(26) | Record Id (not the name) of the email template used for the invitation. Resend Survey Invitation reuses it; if it is blank or deleted, the resend asks for a template.<br>⚙ **Set to the chosen email template when the survey is sent** — [How it works](#calc-resend) |
| `Krow__Survey_View_Count__c` | Survey View Count | Number(18, 0) | How many times the recipient opened the survey page before submitting. The Survey View Count on the Klient Survey adds this up across its responses.<br>⚙ **Counted each time the survey page is opened** — [How it works](#calc-status) |
| `Krow__Survey_Link_Type__c` | Survey Link Type | Picklist | How the respondent reached the survey: Survey Link (personal invitation from the Send Survey screen) or Distribution Link (general link plus email address). Blank for flow and scheduled sends.<br>⚙ **Set automatically by how the survey was sent or started** — [How it works](#calc-link) |
| **Status & Approval** |  |  |  |
| `Krow__Status__c` | Status | Picklist | Where the recipient is with the survey, set automatically:<br>- Sent (default): the invitation has been emailed and not opened yet.<br>- Draft: the survey page has been opened (or started from a distribution link) but not submitted.<br>- Completed: the answers were submitted.<br>Once Completed, the link shows the already-submitted message instead of the questions, and Resend Survey Invitation creates a new survey response instead of resending the same link.<br>⚙ **Setting: Set automatically; Completed blocks re-answering and changes how Resend works** — [How it works](#calc-status) |
| **Assignment & Resource** |  |  |  |
| `Krow__Contact__c` | Contact | Lookup(Contact) | Contact the survey was sent to. Blank for typed-in addresses and distribution links. When filled, Resend Survey Invitation sends to the contact’s current email address.<br>⚙ **Set when the survey is sent to a contact** — [How it works](#calc-send) |
| `Krow__Project_Owner__c` | Project Owner | Lookup(User) | Owner of the Klient Project, so results can be reported and shared by project owner. It does not follow later owner changes on the project, and is not set for queue-owned projects.<br>⚙ **Copied from the Klient Project’s owner when the project is set** — [How it works](#calc-owner) |
| **Relationships** |  |  |  |
| `Krow__Survey__c` | Survey | Master-Detail(Klient Survey) | The Klient Survey this response belongs to. Required and filled automatically on every send. Access to the response follows access to the survey. Deleting a survey that has responses marks it inactive instead, so the responses are kept. |
| `Krow__Account__c` | Account | Lookup(Account) | Customer account the survey was sent for: the account it was sent from, or the project’s Account. Blank for additional email addresses on a Klient Survey Schedule and for distribution links. |
| `Krow__Krow_Project__c` | Klient Project | Lookup(Klient Project) | Klient Project the survey was sent for, from a project or a Klient Survey Schedule that targets projects. Blank for account sends, additional email addresses and distribution links. Setting it fills Project Owner. |
| `Krow__Klient_Survey_Schedule__c` | Klient Survey Schedule | Lookup(Klient Survey Schedule) | Klient Survey Schedule that sent this response; blank for manual sends and distribution links. Editing a schedule that has responses archives it and creates a new one, so these responses stay on the archived schedule. |
| `Krow__Scheduled_Klient_Survey__c` | Scheduled Klient Survey | Lookup(Klient Survey Schedule Dates) | The account or project entry on a schedule (Klient Survey Schedule Dates) this response was sent for; blank for manual sends. Removing an entry that has responses archives it so the link is kept. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce ID of the response. Klient PSA also uses it to build the personal survey link in Response URL. |
| `IsDeleted` | Deleted | Checkbox | Standard Salesforce field. Ticked when the response is in the Recycle Bin. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Standard Salesforce field, present only when multi-currency is turned on. Defaults to the currency of the user who created the record. Survey responses hold no amounts, so Klient PSA does not use it. |
| `CreatedDate` | Created Date | Date/Time | Standard Salesforce field. When the response record was created, which is normally when the survey was sent, or when a distribution link was first opened. |
| `CreatedById` | Created By ID | Lookup(User) | Standard Salesforce field. The user who created the record, meaning the person who sent the survey, the user running the schedule, or the site guest user for distribution links. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Standard Salesforce field. When the response was last changed, for example when the respondent saved or completed it. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | Standard Salesforce field. The user who last changed the response. Changes made by respondents through the survey site show as the site guest user. |
| `SystemModstamp` | System Modstamp | Date/Time | Standard Salesforce field. When the record was last changed by a user or by the system. |
| `LastActivityDate` | Last Activity Date | Date | Standard Salesforce field. Activities are turned off for Klient Survey Responses, so it is always blank. |
| `LastViewedDate` | Last Viewed Date | Date/Time | Standard Salesforce field. When the current user last opened the record. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | Standard Salesforce field. When the current user last viewed the record or something related to it. |

---

# How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA. One rule applies throughout: **values are copied once, when the response is created.** Renaming the contact, project or survey, or editing the survey’s Welcome Note later, does not change responses already sent.

### 1. What is copied when a survey is sent

A survey response is created for each recipient when the survey is sent from the Send Survey screen, by the Send Klient Surveys flow action or by a Klient Survey Schedule.

| **Field** | **Copied from** | **Email placeholder** |
| --- | --- | --- |
| Contact, Contact Name | The contact recipient (blank for typed-in addresses) | [ContactName] |
| Email | The contact’s email, or the typed-in address | — |
| Project Name | The project’s name | [ProjectName] |
| Survey Name, Welcome Note | The Klient Survey | [SurveyTitle], [WelcomeMessage] |
| Logo URL | The logo chosen on the Klient Survey | [logo] |
| User Name | The user sending the survey | — |
| Email Template | The template chosen for the send (on a schedule, its Email Template, or Email Template For Additional Email for additional addresses) | — |

**Example.** A Klient Survey Schedule sends a survey for project Alpha to 2 project contacts and 1 additional email address: **3** responses are created, each with Status Sent. The 2 contact responses have Contact, Contact Name, Email and Project Name "Alpha". The additional-address response has only the Email; Contact, Contact Name, Project Name and Account are blank. If Alpha is later renamed Alpha Phase 2, all the responses keep what was copied at send time.

### 2. Status and Survey View Count

| **Status** | **Set when** | **Survey View Count** |
| --- | --- | --- |
| Sent | The response is created by any send | 0 |
| Draft | The recipient opens the survey page, or starts from a distribution link | +1 each time the page is opened |
| Completed | The answers are submitted, or a one-question survey (NPS, CSAT, Picklist or Emoji) is answered directly from the email | Stops counting |

Once a response is Completed, opening the link shows the survey’s Already Submitted Text (or "Your response is already submitted.") instead of the questions. The Survey View Count on the Klient Survey adds up this field across all its responses.

**Example.** The invitation is sent on Friday (Sent, count 0). The recipient opens it on Monday and closes it (Draft, count **1**), then reopens it on Tuesday and submits (Completed, count **2**). Opening the link again on Wednesday shows the already-submitted message and the count stays 2. A survey whose three responses show 2, 1 and 0 has a Survey View Count of **3**.

### 3. Survey links and distribution links

- **Personal link.** Right after the response is created, Klient PSA builds the Response URL from the survey site address and an encrypted reference to the response, and puts it in the email through [link]. Survey Link Type is Survey Link for sends from the Send Survey screen and blank for flow and scheduled sends.
- **Distribution link.** The survey’s general link asks for an email address first. Klient PSA then creates a Draft response with that Email and Survey Link Type Distribution Link, without a Response URL, Contact, Account or Klient Project.
- **Resuming.** If someone opens the distribution link again with the same email address before submitting, Klient PSA resumes their latest Draft Distribution Link response for that survey, with the answers already saved.

**Example.** Someone opens the distribution link, enters jane@example.com, answers 3 of 5 questions and leaves: **1** Draft response exists. The next day she enters the same address and continues with her 3 answers in place, still **1** response. Once she submits it is Completed, so if she uses the link again with the same address a **second** response is started.

### 4. Resend Survey Invitation

| **Status of the response** | **What Resend does** |
| --- | --- |
| Sent or Draft | Emails the same Response URL again; no new record |
| Completed | Creates a new response (Status Sent) for the same survey, contact and project, emails its new link and opens it |

- The email uses the template stored in Email Template. If it is blank or the template no longer exists, you pick another one; it is saved only on the new response created for a Completed one.
- With a Contact, the email goes to the contact’s current email address. Without a Contact, the stored Email is used; a response with neither cannot be resent.

**Example.** SR-014 is Draft: Resend emails its existing link and the recipient still has **1** response. SR-015 is Completed: Resend creates a new response (for example SR-031) with Status Sent and a new link, so that recipient now has **2** responses and SR-015 keeps its submitted answers.

### 5. Project Owner

When a response is created with a Klient Project, or saved with a different Klient Project, Klient PSA copies that project’s owner into Project Owner. Projects owned by a queue are skipped. Later changes to the project’s owner are not copied to existing responses.

**Example.** Project Alpha is owned by Maria. **4** responses sent for Alpha all show Project Owner Maria. Alpha is then reassigned to Tom: the 4 existing responses still show Maria, and only responses created afterwards show Tom. Changing one response’s Klient Project to Beta, owned by Sam, sets its Project Owner to Sam.

---

# Buttons & Components

| **Button / Link** | **Description** |
| --- | --- |
| Resend Survey Invitation | Sends the survey invitation email again to this response’s recipient, using the email template saved on the response. If the survey has not been completed yet, the same survey link is sent again. If the recipient has already completed it, a new survey response (Status Sent) is created for the same survey, contact and project, the new invitation is sent, and you are taken to the new response. When the response has no contact, you must pick an email template that uses the survey tokens before sending. The action cannot run if the survey site URL is not set in the Klient configuration, if the saved email template is missing or no longer exists, or if the response has neither a contact nor an email address. Available as a quick action on the record page and as a button in Salesforce Classic. See [Resend Survey Invitation](#calc-resend) for an example. |

---

# Related Articles

[Klient Survey](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-object-reference&tab=helparticle)
[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Klient Survey Answer](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-answer-object-reference&tab=helparticle)
