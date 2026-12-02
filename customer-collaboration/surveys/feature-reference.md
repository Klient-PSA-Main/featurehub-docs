---
title: "Surveys - Feature Reference"
type: "Feature Reference"
feature: "Surveys"
category: "Customer Collaboration"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PbtKAE"
keywords: "surveys, feature reference, CSAT, NPS, emoji, survey builder, send survey, response tracking, embedded questions, drag and drop, question reordering, question order, sequence"
---

# Surveys - Feature Reference

> Comprehensive reference for all Klient PSA Surveys capabilities: survey builder, question types, distribution methods, embedded email questions, and response management.

*Feature Reference · [Surveys](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PbtKAE)*

---

Feature Reference

# Surveys

Comprehensive documentation for all Surveys capabilities organized by category. Covers survey creation, question types, distribution methods, embedded email questions, and response management.

Survey Builder [Create New Survey](#1-1) [Clone from Existing](#1-2) [Add Questions](#1-3) [Question Types](#1-4) [Custom CSAT Labels](#1-5) [NPS Zero Scale](#1-6) [Survey Branding](#1-7) [Embedded Email Question](#1-8) [Question Reordering](#1-9) [Deleting Questions](#1-10)

Survey Distribution [Send from Project](#2-1) [Send from Account](#2-2) [Send via Flow (API)](#2-3) [Email Templates](#2-4) [Embedded Email Questions](#2-5) [Distribution URL](#2-6) [Surveys as Forms](#2-7)

Response Management [Survey Response Record](#3-1) [Response Statuses](#3-2) [Question-Level Responses](#3-3) [Resend Survey Invitation](#3-4) [Survey Deletion Prevention](#3-5)

---

## Survey Builder

Build and configure surveys with multiple question types, branding options, and embedded email question support.

### 1.1 Create New Survey

#### What

Create a new blank survey from the Configure Survey tab. Each survey is a Krow__Survey__c record that serves as the container for questions, branding, and distribution settings.

#### Who

Project Managers, Customer Success Managers, and Admins who need to collect feedback from clients or stakeholders.

#### Why

Provides a structured way to gather customer satisfaction data, project feedback, or any other structured input directly within the Klient PSA platform.

#### How to Use

1. Navigate to the Configure Survey tab in the App Launcher.
2. The Configure Survey page defaults to the Select From Existing tab if surveys already exist. To create a new survey, switch to the New tab. If no surveys exist, only the New tab is shown.
3. Enter a Survey Title (required), optionally select a Type and add a Description.
4. Click Next to proceed to the Add Question step where you can add and configure questions.
5. Click Next to proceed to the Branding step where you can upload a logo, add a welcome note, and customize button and exit note text.
6. Click Save to save the survey.

![Screenshot of Survey Builder showing question list, question type icons, branding section with logo upload and welcome note](https://klient.com/wp-content/uploads/2026/06/survey-builder-main-interface.png)

**Tips:**

- Use a clear, descriptive name for your survey so it is easy to identify when sending from Project or Account records.
- You can also clone an existing survey to reuse questions and branding (see 1.2).

### 1.2 Clone from Existing Survey

#### What

Duplicate an existing survey including all its questions, settings, and branding configuration. Creates a new `Krow__Survey__c` record with copies of all associated `Krow__Survey_Question__c` records.

#### Who

Users who want to reuse a proven survey structure for new projects or time periods without rebuilding from scratch.

#### Why

Saves time when sending similar surveys repeatedly. Ensures consistency in survey design across multiple projects or accounts.

#### How to Use

1. Navigate to the Configure Survey tab.
2. Select an existing survey from the survey list.
3. Click Next to proceed through the question configuration and reach the Branding section.
4. Click the Clone button in the footer of the Branding section.
5. A modal dialog appears with the survey title pre-filled as {OriginalSurveyName}_Clone and the original description. Edit the name and description as needed, and optionally upload a new logo.
6. Click Create Survey to save the clone.
7. A new survey is created with all questions and configuration copied. You are redirected back to the survey list, where the cloned survey now appears.
8. Select the cloned survey to modify it as needed (rename, add/remove questions, update branding).

**Tips:**

- Cloning copies questions and branding but does not copy prior survey responses.
- Consider creating a "template" survey that you clone each time a new feedback cycle begins.

### 1.3 Add Questions

#### What

Add individual questions to a survey using the Add Question interface. Each question is stored as a `Krow__Survey_Question__c` record linked to the parent survey. The interface provides a type selector to choose from six available question types.

#### Who

Survey creators and project managers building out their feedback forms.

#### Why

Questions are the core building blocks of any survey. The flexible type selector allows you to mix quantitative ratings (CSAT, NPS) with qualitative free-text responses.

#### How to Use

1. Navigate to the Configure Survey tab.
2. Select an existing survey from the survey list.
3. Click **Add Question**.
4. Select a **Question Type** from the type selector (see 1.4 for all types).
5. Enter the **Question Text**.
6. Configure any type-specific options (rating labels, scale settings, answer choices).
7. Click **Save** to add the question to the survey.

![Screenshot of Add Question panel showing CSAT, NPS, Emoji, Text, Radio Button, and Checkbox question type options](https://klient.com/wp-content/uploads/2026/06/survey-add-question-all-types.png)

**Tips:**

- Questions are automatically assigned a sequence number.
- Keep surveys concise. Shorter surveys tend to get higher completion rates.

### 1.4 Question Types

#### What

Six question types are available for Klient Surveys. Each type provides a different response format suited to different feedback needs.

#### Who

Survey creators who need to select the right question format for the data they want to collect.

#### Why

Different feedback scenarios require different response formats. CSAT and NPS provide industry-standard satisfaction metrics, while text, radio, and checkbox types support custom data collection.

#### Available Question Types

| Type | Description | Response Format | Can Embed in Email |
| --- | --- | --- | --- |
| **CSAT** | Customer Satisfaction rating using a star-based scale. Supports custom low/high labels (see 1.5). | Star rating (1-5) | Yes |
| **NPS** | Net Promoter Score on a 0-10 scale. Includes option to show zero (see 1.6). | Numeric scale (0-10) | Yes |
| **Emoji** | Visual emoji-based sentiment rating for quick, intuitive feedback. | Emoji selection | Yes |
| **Text** | Open-ended free-text response for qualitative feedback. | Free text | No |
| **Radio** | Single-select from predefined answer choices. | Single selection | Yes |
| **Checkbox** | Multi-select from predefined answer choices. | Multiple selections | No |

**Tips:**

- CSAT, NPS, Radio and Emoji question types can be embedded in email (see 1.8 and 2.5). Other types require the respondent to open the full survey.
- Use NPS for benchmarking loyalty over time. Use CSAT for transactional satisfaction after milestones.
- Combine a rating question (CSAT/NPS) with a follow-up Text question to capture both quantitative scores and qualitative context.

### 1.5 Custom CSAT Rating Labels

#### What

Customize the labels displayed beneath each star on CSAT rating questions. By default, the scale uses generic text such as "Very Poor," "Poor," "OK," "Good," and "Excellent," but you can edit any or all of them. The number of labels adjusts automatically based on the Scale the user selects.

#### Who

Survey creators who want to provide clearer context for respondents on what each point of the CSAT rating scale represents.

#### Why

Custom labels reduce ambiguity and help respondents understand exactly what each rating value means in context, leading to more accurate and consistent feedback.

#### How to Use

1. Add or edit a **CSAT** question in the survey builder.
2. Select the desired Scale from the Scale dropdown â€” the corresponding number of label fields appears beneath the stars.
3. Click each label field below the stars and enter your custom text.
4. Save the question. Labels will appear below the star rating on the survey form.

**Tips:**

- **Custom labels are optional.** Earlier versions blocked saving a CSAT question until every label was filled in; that requirement was removed. Leave a label blank and the default wording for that point on the scale is used instead.
- Double quotes (") are not permitted in a custom label and the builder will reject them. Use an apostrophe or rephrase.
- Keep labels short and clear. They appear below the star icons and should be readable at a glance.
- Examples: "Not at all likely" / "Extremely likely" or "Poor" / "Excellent".

### 1.6 NPS Zero Scale

#### What

NPS (Net Promoter Score) question type using the standard 0-10 scale with customizable endpoint labels. This aligns with the standard NPS methodology used industry-wide.

#### Who

Survey creators measuring customer loyalty using standard NPS methodology.

#### Why

A 0-10 scale aligns with industry-standard NPS, ensuring scores are comparable to external benchmarks. Custom endpoint labels clarify what the lowest and highest values mean to the respondent.

#### How to Use

1. Add or edit an **NPS** question in the survey builder.
2. Set the Scale (default 10 â€” produces a 0-10 scale).
3. Enter a Low Label (e.g., "Not at all likely") and a High Label (e.g., "Extremely likely").
4. Save the question.

**Tips:**

- Keep endpoint labels short â€” only the two ends are labeled, so they should anchor the full meaning of the scale.
- NPS scoring: 0-6 Detractors, 7-8 Passives, 9-10 Promoters.

### 1.7 Survey Branding

#### What

Customize the visual identity and messaging of your survey, including logo, welcome note, action button labels, and the message shown when a respondent revisits a completed survey.

#### Who

Survey creators and admins who want to present a professional, branded experience to respondents.

#### Why

Branded surveys build trust, reinforce organizational identity, and guide respondents smoothly through the survey flow.

#### Branding Options

| Setting | Description |
| --- | --- |
| **Logo** | Upload or reference a logo image to display at the top of the survey. |
| **Welcome Note** | Introductory text shown before the survey questions begin. |
| **Begin Button Text** | Custom label for the button that starts the survey. |
| **Submit Button Text** | Custom label for the survey submission button. |
| **Exit Button Text** | Custom label for the exit/close button. |
| **Already Submitted Text** | Message displayed when a respondent attempts to take a survey they have already completed. |

![Screenshot of Survey branding section showing logo upload, welcome note, begin survey text, submit text, and exit note fields](https://klient.com/wp-content/uploads/2026/06/survey-branding-configuration.png)

**Tips:**

- Keep the welcome note brief and friendly. Let respondents know approximately how long the survey will take.
- The "Already Submitted" text prevents confusion when respondents click a survey link a second time.

### 1.8 Embedded Email Question Config

#### What

Configure which question is embedded directly in the survey invitation email. A dropdown on the survey lets you select one question to render inline in the email body. NPS, CSAT, Radio and Emoji question types support email embedding. Each survey supports one embedded question.

#### Who

Survey creators who want to maximize response rates by allowing recipients to start responding directly from the email.

#### Why

Embedding a question in the email reduces friction. Recipients can respond with a single click instead of navigating to an external page first, significantly increasing response rates.

#### How to Use

1. Ensure your survey has at least one NPS/CSAT/Radio/Emoji question.
2. In the survey configuration, locate the **Embedded Email Question** dropdown.
3. Select the NPS/CSAT/Radio/Emoji question you want embedded in the email.
4. Save the survey. When sent, the selected question will render inline in the email body (see 2.5 for behavior details).

![Screenshot of Embed the following question directly in the email dropdown with NPS and CSAT question options listed](https://klient.com/wp-content/uploads/2026/06/survey-embedded-email-question-config.png)

**Tips:**

- Only **one question** per survey can be embedded in email.
- NPS, CSAT, Radio and Emoji types are eligible for embedding. Text and Checkbox cannot be embedded.
- For single-question surveys, the embedded response auto-submits. For multi-question surveys, it pre-selects the answer and redirects to the full survey (see 2.5).

### 1.9 Question Reordering (Drag and Drop)

#### What

Reorder survey questions by dragging them into position in the question list on the Configure Survey tab (v51.12). Grab a question by the grip handle on the left of its card and drop it where you want it. Question numbers renumber straight away, and the new order is written to `Krow__Sequence__c` when you save the survey. Editing the sequence number on the question record by hand still works and is described under Manual Sequence Editing below.

#### Who

Survey creators who need to rearrange the order questions appear to respondents.

#### Why

Question order affects response quality. Leading with easy questions builds momentum, and grouping related questions improves the respondent experience. Dragging a question is a single gesture, where renumbering by hand previously meant editing a sequence value on every question you wanted to move.

#### How to Use

1. Open the survey and go to the **Configure Survey** tab to view the list of questions.
2. Point at the question you want to move and grab the **grip handle** at the left edge of its card. The cursor changes to a grab cursor.
3. Drag up or down. A dashed blue outline shows where the question will land.
4. Drop the question. Question numbers renumber immediately across the whole list.
5. Click **Save** to store the new order. Until you save, the reorder exists only in the builder.

**Tips:**

- The drag handle is hidden when a survey has only one question. There is nothing to reorder.
- Questions move vertically only, and only by the handle. Dragging the body of the card does not move it, so you can still click into the question to edit it.
- A reorder on its own counts as a change to the survey, so **Save** will commit it even if you changed nothing else.
- Custom CSAT and Emoji rating labels travel with their own question. After a move, each question keeps its own labels in the question list and in the edit dialog.
- Navigating away without saving discards the reorder, and the questions return to their saved order.

#### Effect on the Embedded Email Question

The **Embedded Email Question** picker (see 1.8) follows the new order. After a reorder the dropdown lists the questions in their new sequence, and whichever question you had selected stays selected. The embedded question is tracked by the question itself, not by its position, so moving questions around never silently re-points the embedded selection at a different question.

#### Manual Sequence Editing

The sequence field on the question record remains editable for admins who prefer to set order values directly, or who are reordering questions from a data load rather than from the builder. When you change a question's sequence number this way, Klient automatically renumbers adjacent questions to keep the order sequential.

1. Open the `Krow__Survey_Question__c` record you want to move.
2. Edit the **Sequence** (`Krow__Sequence__c`) field and set the new sequence number.
3. Save. Adjacent questions are renumbered to accommodate the change, unless auto-reorder is switched off (see below).

#### Technical Details

| Detail | Description |
| --- | --- |
| **Field** | `Krow__Sequence__c` on `Krow__Survey_Question__c` |
| **Drag and drop** | Available on the Configure Survey question list from v51.12. The reorder is held in the builder and only written on **Save**, which stamps `Krow__Sequence__c` on every question to match the order shown on screen. |
| **Manual edit behavior** | Changing a sequence value on the record triggers auto-renumbering of adjacent questions. |
| **Config Flag** | `Krow__Skip_Survey_Ques_Sequence_Auto_Reorder__c` on the **Klient Configuration** custom setting (`Krow__Krow_Configuration__c`) - when checked, automatic renumbering of adjacent questions is disabled and you control all sequence numbers yourself. It is checked by default. Drag and drop in the builder writes the full sequence itself and does not depend on this flag. |
| **Ordering on read** | Questions are read back ordered by `Krow__Sequence__c`, then by created date, so the respondent-facing survey, the builder, and the embedded question picker all show the same order. |

**Tips:**

- For bulk reordering outside the builder, consider checking `Krow__Skip_Survey_Ques_Sequence_Auto_Reorder__c`, setting all sequences manually, then unchecking it.
- Auto-renumbering on a manual sequence edit only affects adjacent questions, not the entire survey.
- If a drag ever leaves the list in an inconsistent state, the builder re-renders the questions in their last known good order instead of saving a partial one. Drag the question again.

### 1.10 Deleting Questions

#### What

Remove a question from a survey using the Delete button on each question. Deleting a question removes it from the survey configuration but does not delete existing response data for that question.

#### Who

Survey creators who need to remove outdated or unnecessary questions from a survey.

#### Why

Keeping surveys lean improves response rates. Removing irrelevant questions ensures respondents only see what matters.

#### How to Use

1. Open the survey and view the list of questions.
2. Click the **Delete** button on the question you want to remove.
3. Confirm the deletion.

#### Important Constraints

- **Cannot delete the embedded question:** If a question is currently configured as the embedded email question (see 1.8), attempting to delete it will display an error toast. You must first change or remove the embedded question selection before deleting.
- **Existing responses preserved:** Deleting a question does not delete any `Krow__Survey_Question_Response__c` records that were already collected for that question. Historical response data is retained.

**Tips:**

- If you want to delete the embedded question, first go to the Embedded Email Question dropdown (1.8) and deselect it or choose a different question.
- Consider whether you truly need to delete a question or if it would be better to create a new cloned survey for future use.

---

## Survey Distribution

Methods for sending surveys to contacts, including manual sends from records, automated sends via Flow, and public distribution URLs.

### 2.1 Send from Project

#### What

Send a survey directly from a Project record using the Send Survey button. Opens a dialog to select a survey, email template, and one or more contacts associated with the project.

#### Who

Project Managers who want to collect feedback from project stakeholders at key milestones or project completion.

#### Why

Sending from the Project record automatically links the survey response to the project, providing context for feedback analysis and reporting.

#### How to Use

1. Navigate to a **Project** (`Krow__Project__c`) record.
2. Click the **Send Survey** button.
3. In the dialog, select:

  - **Survey:** Choose which survey to send.
  - **Email Template:** Select a Visualforce email template (required for embedded questions; see 2.4).
  - **Contacts:** Select one or more contacts to receive the survey.

4. Click **Send**. A `Krow__Survey_Response__c` record is created for each contact with status "Sent".

![Screenshot of Send Survey modal showing email template dropdown, contact selection list, and additional email addresses field](https://klient.com/wp-content/uploads/2026/06/send-survey-dialog-project.png)

**Tips:**

- The survey response record links back to both the Project and the Contact, making it easy to report on satisfaction by project.
- Ensure your email template supports embedded questions if you configured one (see 1.8 and 2.4).

### 2.2 Send from Account

#### What

Send a survey from an Account record. Works identically to Send from Project (2.1) but initiated from the Account context. The survey response links to the Account instead of a Project.

#### Who

Account Managers and Customer Success Managers who want to collect general account-level feedback not tied to a specific project.

#### Why

Account-level surveys capture overall relationship health and satisfaction, separate from individual project feedback.

#### How to Use

1. Navigate to an **Account** record.
2. Click the **Send Survey** button.
3. Select the **Survey**, **Email Template**, and **Contacts**.
4. Click **Send**.

**Tips:**

- Use account-level surveys for periodic relationship health checks (e.g., quarterly CSAT).
- The same survey can be sent from both Project and Account contexts.

### 2.3 Send via Flow (API)

#### What

Programmatically send surveys using the `@InvocableMethod` action "Send Klient Surveys". This enables automated survey distribution from Flows, Process Builder, or Apex code.

#### Who

Salesforce Admins and Developers who want to automate survey distribution based on business events (e.g., project completion, milestone reached, case closed).

#### Why

Automation ensures surveys are sent consistently and at the right time without manual intervention. Ideal for high-volume or event-driven survey distribution.

#### Invocable Method Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `contactId` | Yes | The Id of the Contact to receive the survey. |
| `projectId` | No | The Id of the Project to associate with the response. |
| `surveyId` | No | The Id of the Survey to send. |
| `templateId` | No | The Id of the Visualforce email template to use. |
| `orgWideEmailAddressId` | No | Org-Wide Email Address Id to use as the sender. |
| `emailCSV` | No | Comma-separated email addresses for additional recipients. |
| `contactIdCommaSeparated` | No | Comma-separated Contact Ids to send to multiple contacts in one invocation. |

#### Limitations

- A **Contact record is required**. The invocable method cannot send to an email address without an associated Contact.
- When used outside Project/Account context, the survey response will not be linked to a Project or Account unless `projectId` is explicitly provided.

**Tips:**

- Use this in a Record-Triggered Flow on `Krow__Project__c` to auto-send surveys when a project status changes to "Completed".
- Combine with `orgWideEmailAddressId` to send from a branded team address rather than the running user's email.
- Use `contactIdCommaSeparated` to send to multiple contacts in a single Flow action.

### 2.4 Email Templates

#### What

Visualforce email templates are required for survey invitation emails, especially when using embedded questions. The template controls the email layout and renders the embedded CSAT or NPS question inline.

#### Who

Salesforce Admins who configure email templates for survey distribution.

#### Why

Visualforce templates are needed to render interactive survey components (CSAT ratings, NPS scales, Radio and Emoji) directly in the email body. Standard email templates cannot render these components.

#### How to Use

1. Create a **Visualforce Email Template** in Salesforce Setup.
2. Use the appropriate Klient merge fields and components to render the embedded question.
3. When sending a survey (from Project, Account, or Flow), select this template in the **Email Template** field.

**Tips:**

- See the related article [How do I create a Survey Email Template](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=How-do-I-create-a-Survey-Email-Template) for step-by-step template creation instructions.
- Test your template by sending a survey to yourself before distributing to clients.

### 2.5 Embedded Email Questions

#### What

When a survey has an embedded question configured (see 1.8), the CSAT/NPS scale/Radio/Emoji renders directly in the invitation email body. The behavior differs based on whether the survey has one question or multiple.

#### Who

Survey recipients who receive the email and survey creators who configure the experience.

#### Why

Embedded questions dramatically increase response rates by reducing the effort to respond. A single click in the email captures the response.

#### Behavior by Survey Size

| Scenario | Behavior |
| --- | --- |
| **Single-question survey** | Clicking a CSAT star/NPS score/Radio/Emoji in the email auto-submits the response. The survey is marked as Completed immediately. |
| **Multi-question survey** | Clicking a CSAT star/NPS score/Radio/Emoji in the email pre-selects that answer, then redirects the respondent to the full survey page to complete remaining questions. |

![Screenshot of survey invitation email with CSAT star rating embedded directly in email body for one-click response](https://klient.com/wp-content/uploads/2026/06/survey-email-embedded-csat-stars.png)

**Tips:**

- For the fastest feedback collection, create a single-question CSAT or NPS survey with email embedding. Recipients respond with one click.
- For multi-question surveys, place the embedded question first so respondents see their pre-selected answer when the full survey loads.

### 2.6 Generate Distribution URL

#### What

Generate a shareable public URL for a survey. The URL can be distributed through any channel (email, chat, website, etc.) and does not require Salesforce authentication to access.

#### Who

Users who need to distribute surveys outside the standard email-based send flow, such as posting a link on a website, sharing in a chat, or including in a newsletter.

#### Why

Distribution URLs provide maximum flexibility for sharing surveys. They work in any channel and do not require the recipient to be a Salesforce Contact.

#### How to Use

1. Navigate to the **Survey record**.
2. Click the **Generate Distribution URL** button.
3. Copy the generated URL.
4. Share the URL through your preferred channel.

![Screenshot of Klient Survey record page showing Generate Distribution URL button and resulting URL field](https://klient.com/wp-content/uploads/2026/06/survey-generate-distribution-url.png)

**Tips:**

- Distribution URLs create anonymous responses unless the respondent is identified through form fields.
- This is also the mechanism behind Surveys as Forms (see 2.7).

### 2.7 Surveys as Forms

#### What

Use a survey's public Distribution URL as a persistent form. Respondents can access the form at any time, and their progress is auto-saved. If a respondent leaves and returns, they can resume where they left off. Added in version 50.11.

#### Who

Teams that need to collect structured data through a public-facing form (e.g., intake forms, feedback forms on a website, onboarding questionnaires).

#### Why

Surveys as Forms enable data collection beyond traditional survey use cases. Auto-save and resume capabilities reduce abandonment for longer forms.

#### How to Use

1. Create a survey with the questions you need for your form.
2. Generate a **Distribution URL** (see 2.6).
3. Share the URL publicly (embed on a website, share via link, etc.).
4. Respondents fill out the form. Progress is auto-saved with a "Draft" status.
5. When the respondent completes and submits, the status changes to "Completed".

![Screenshot of Klient Survey displayed as a web form with auto-save indicator and public URL in browser address bar](https://klient.com/wp-content/uploads/2026/06/survey-as-form-public-page.png)

**Tips:**

- Respondents can resume a partially completed form if they return to the same URL in the same browser.
- Partial submissions appear as "Draft" status in survey responses, allowing you to follow up on incomplete forms.
- This feature was added in **v50.11**.

---

## Response Management

Track, manage, and follow up on survey responses at both the survey and individual question level.

### 3.1 Survey Response Record

#### What

A `Krow__Survey_Response__c` record is automatically created when a survey is sent to a contact. It tracks the overall response status, links to the contact, survey, and optionally the project or account. The response date is recorded when the survey is completed.

#### Who

Project Managers and Customer Success teams who review and analyze survey feedback.

#### Why

The response record is the central object for tracking who received a survey, whether they responded, and when. It enables reporting, dashboards, and follow-up workflows.

#### Key Fields

| Field | Description |
| --- | --- |
| **Status** | Current status of the response (see 3.2). |
| **Contact** | The Contact who received the survey. |
| **Survey** | The parent Survey record. |
| **Response Date** | Date/time when the survey was completed. |
| **Project** | Associated Project (if sent from Project context). |
| **Account** | Associated Account (if sent from Account context). |

![Screenshot of Survey Response record page showing response status field, related question response records, and Resend button](https://klient.com/wp-content/uploads/2026/06/survey-response-record-detail.png)

**Tips:**

- Build Salesforce reports on `Krow__Survey_Response__c` to track response rates by project, account, or time period.
- Use list views filtered by Status = "Sent" to identify non-respondents for follow-up.

### 3.2 Response Statuses

#### What

Survey responses progress through defined statuses that indicate where the respondent is in the survey lifecycle.

#### Who

Anyone reviewing survey response data or building reports and automations based on response status.

#### Why

Status tracking enables follow-up actions: resend invitations for "Sent" (no response), follow up on "Draft" (partial), and analyze "Completed" responses.

#### Status Values

| Status | Description |
| --- | --- |
| **Sent** | The survey invitation email has been delivered to the contact. No response has been received yet. |
| **Draft** | The respondent has started the survey (or form) but has not completed all questions. This status is used with the Surveys as Forms feature (2.7) when auto-save captures partial progress. |
| **Completed** | The respondent has answered all questions and submitted the survey. |

**Tips:**

- Use the "Resend Survey Invitation" action (see 3.4) to follow up with contacts whose status is still "Sent".
- "Draft" status is primarily seen with Surveys as Forms (2.7) where auto-save creates partial responses.

### 3.3 Question-Level Responses

#### What

Individual answers are stored as `Krow__Survey_Question_Response__c` records, one per question per survey response. These records capture the specific answer for each question and link to both the parent response and the question.

#### Who

Analysts and admins who need to examine individual question results, build question-level reports, or integrate survey data with other systems.

#### Why

Question-level response records enable granular analysis: average CSAT scores, NPS calculation, response distribution per question, and cross-question correlation.

#### Data Model

- Each `Krow__Survey_Question_Response__c` links to a parent `Krow__Survey_Response__c` and a `Krow__Survey_Question__c`.
- The answer value is stored in one of three fields depending on question type: `Krow__Rating__c` (numeric, for CSAT, NPS, and Emoji), `Krow__Text_Response__c` (Text), or `Krow__Picklist_Response__c` (Radio and Checkbox).
- Three formula fields classify each answer automatically: `Krow__Promoter__c`, `Krow__Passive__c`, and `Krow__Detractor__c`. Each returns 1 or 0, so summing them in a report produces NPS and CSAT counts without any manual bucketing. For NPS, Promoter is a 9 or 10, Passive is a 7 or 8, and Detractor is 6 or below. For CSAT on the 5-point scale, Promoter is 4 or above and Detractor is 3 or below.

**Tips:**

- Build reports on the **Surveys with Survey Responses with Survey Question Responses** report type, grouped by question, to see aggregate results.
- Do not bucket NPS ratings by hand. Summarize `Krow__Promoter__c` and `Krow__Detractor__c` as Sum, then add a summary formula: `(Promoter:SUM - Detractor:SUM) / RowCount`. A full walkthrough is in Section 4 of the Admin Guide.
- **Always filter a scoring report down to a single question** using Survey Question ID. `Krow__Passive__c` returns 1 for every Text, Emoji, Radio, and Checkbox answer, because Promoter and Detractor only evaluate NPS and CSAT. An unfiltered report inflates Passives and can report roughly half your true NPS. Filtering by Survey Type is not sufficient, since it tags the survey rather than the question.

### 3.4 Resend Survey Invitation

#### What

A quick action on the Survey Response record that resends the survey invitation email to the contact. Opens a modal where you can select the email template. Cannot overwrite an existing completed response.

#### Who

Project Managers and Customer Success teams following up with non-respondents.

#### Why

Resending reminders to non-respondents increases overall response rates without creating duplicate response records.

#### How to Use

1. Navigate to a **Survey Response** (`Krow__Survey_Response__c`) record with status "Sent" (not yet responded).
2. Click the **Resend Survey Invitation** quick action.
3. In the modal, select an **Email Template**.
4. Click **Send** to resend the invitation.

![Screenshot of Resend Survey Invitation modal showing email template dropdown, Cancel and OK buttons, and validation messages](https://klient.com/wp-content/uploads/2026/06/resend-survey-invitation-modal.png)

#### Constraints

- **Cannot overwrite existing responses:** If the survey has already been completed, resending will not clear or reset the existing answers.

**Tips:**

- Wait a reasonable period (e.g., 3-5 business days) before resending to avoid appearing pushy.
- Consider using a different email template for the reminder to vary the messaging.

### 3.5 Survey Deletion Prevention

#### What

The `KlientPreventDeletionSurvey` page provides a safeguard to prevent accidental deletion of survey records. This protects surveys that may have associated responses and historical data.

#### Who

Salesforce Admins responsible for data integrity and governance.

#### Why

Deleting a survey could orphan associated response records and destroy historical feedback data. This safeguard ensures surveys are not accidentally removed.

#### Details

- The `KlientPreventDeletionSurvey` Visualforce page is used as part of the deletion prevention mechanism.
- When a user attempts to delete a survey, the system checks for associated data and prevents deletion if responses exist.

**Tips:**

- If you truly need to remove a survey, consider archiving it or deactivating it rather than deleting.
- Contact your Salesforce Admin if you need to delete a survey that has existing responses.

---

## Quick Reference Index

| # | Sub-Feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Create New Survey | Survey Builder | Create a blank survey from the Klient Surveys list |
| 1.2 | Clone from Existing Survey | Survey Builder | Duplicate a survey with all questions and settings |
| 1.3 | Add Questions | Survey Builder | Add questions using the type selector interface |
| 1.4 | Question Types | Survey Builder | Choose from CSAT, NPS, Emoji, Text, Radio, Checkbox |
| 1.5 | Custom CSAT Rating Labels | Survey Builder | Customize labels on CSAT star ratings |
| 1.6 | NPS Zero Scale | Survey Builder | Include zero in the NPS 0-10 scale |
| 1.7 | Survey Branding | Survey Builder | Configure logo, welcome note, button text, messages |
| 1.8 | Embedded Email Question Config | Survey Builder | Select NPS/CSAT/Radio/Emoji question to embed in invitation email |
| 1.9 | Question Reordering | Survey Builder | Drag questions into a new order (v51.12), or set sequence numbers manually |
| 1.10 | Deleting Questions | Survey Builder | Remove questions while preserving response data |
| 2.1 | Send from Project | Survey Distribution | Send survey to contacts from a Project record |
| 2.2 | Send from Account | Survey Distribution | Send survey to contacts from an Account record |
| 2.3 | Send via Flow (API) | Survey Distribution | Automate survey sends with @InvocableMethod |
| 2.4 | Email Templates | Survey Distribution | Visualforce templates for embedded question rendering |
| 2.5 | Embedded Email Questions | Survey Distribution | CSAT/NPS/Radio/Emoji rendered in email with auto-submit or redirect |
| 2.6 | Generate Distribution URL | Survey Distribution | Create shareable public link for a survey |
| 2.7 | Surveys as Forms | Survey Distribution | Public URL with auto-save and resume (v50.11) |
| 3.1 | Survey Response Record | Response Management | Track response status, contact, survey, and dates |
| 3.2 | Response Statuses | Response Management | Sent, Draft, Completed lifecycle tracking |
| 3.3 | Question-Level Responses | Response Management | Individual answer records per question per response |
| 3.4 | Resend Survey Invitation | Response Management | Resend email to non-respondents without duplicating |
| 3.5 | Survey Deletion Prevention | Response Management | Prevent accidental deletion of surveys with responses |
