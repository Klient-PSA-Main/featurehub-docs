---
title: "Surveys - Admin Guide"
type: "Admin Guide"
feature: "Surveys"
category: "Customer Collaboration"
published: "2026-10-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PYfKAM"
keywords: "surveys admin, setup, configuration, permissions, guest user, site URL, email templates, troubleshooting"
---

# Surveys - Admin Guide

> Setup and configuration guide for Klient PSA Surveys. Covers Salesforce Site setup, Guest User licensing, permissions, Survey Site URL, email templates, reporting on survey results, and troubleshooting.

*Admin Guide · [Surveys](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PYfKAM)*

---

Admin Guide

# Surveys

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### Contents

1. [Setup Steps](#setup-steps)
2. [Permission Configuration](#permissions)
3. [Troubleshooting](#troubleshooting)
4. [Reporting on Survey Results](#reporting)
5. [Deployment Checklist](#checklist)

---

## 1. Setup Steps

Step 1: Create or Reuse Klient PSA Site ▼

**Why:** Klient PSA requires a Salesforce Site to host public-facing survey pages. We recommend ONE shared "Klient PSA" site reusable across all features requiring guest access (Surveys, Snap Workspace, etc.).

1. Navigate to **Setup → Sites**.
2. Check for an existing "Klient PSA" site. If one exists, set its Active Site Home Page to Survey, then skip to Step 2. Survey links open the site's home page, so surveys do not load if it is set to another page.
3. Click **New** to create a new Site.
4. Configure the following:

  - **Site Label:** Klient PSA
  - **Active Site Home Page:** Survey
  - Check the **Active** checkbox

5. Click **Save** and note the Site URL. You will need it in Step 4.

![Screenshot of the Salesforce Site Edit page showing an active site with Active Site Home Page set to Survey](https://klient.com/wp-content/uploads/2026/10/surveys-salesforce-site-home-page-survey.png)

Step 2: Assign Klient PSA License to Site Guest User ▼

**Why:** Guest users require a Klient PSA managed package license to access survey pages. Without it, users will encounter authorization errors when attempting to load surveys.

1. Navigate to **Setup → Sites** and click the Klient PSA site name.
2. Click **Public Access Settings**.
3. Click **View Users**, then click the guest user name.
4. In the **Managed Packages** section, select **Klient PSA**.
5. Click **Save**.

![Screenshot of Guest User profile page showing Managed Packages section with Klient PSA license selected](https://klient.com/wp-content/uploads/2026/06/guest-user-klient-license-assignment.png)

Step 3: Configure Guest User Permissions ▼

**Why:** Guest users need specific object permissions and a dedicated permission set to load survey and workspace data. Without these, the survey page will return "insufficient permission" errors.

1. From the **Public Access Settings** page (accessed in Step 2), assign the **Klient Guest User** (Krow__Krow_Guest_User) permission set to the guest user profile.
2. Click **Save**.

**Tip:** These permissions prevent "insufficient permission" errors when guests access the survey page. If you see this error after setup, revisit this step to confirm both the permission set and object-level Read access are in place.

Step 4: Configure Survey Site URL Custom Setting ▼

**Why:** This custom setting tells Klient PSA where to route survey links. The value must match your Salesforce Site URL exactly. If it is missing or incorrect, survey links will point to an invalid address.

1. Navigate to **Setup → Custom Settings**.
2. Find **Klient Configuration** (Krow__Krow_Configuration__c) and click **Manage**.
3. Click **Edit** (or **New** if no record exists).
4. Set the **Survey Site URL** field to your Site URL from Step 1.

  - Example: `https://yourorg.my.salesforce-sites.com/KlientPSA`

5. Click **Save**.

Step 5: Create or Configure Survey Email Templates ▼

**Why:** Surveys require email templates to send invitations to respondents. Klient PSA supports two types of templates, each serving a different purpose.

#### Visualforce Email Templates (Required for Embedded Questions)

Visualforce templates are **required** if you want to embed CSAT or NPS rating questions directly in the email body. Respondents can select a rating without leaving their inbox.

1. Navigate to **Setup → Email Templates**.
2. Open the **Project_Surveys** folder. The Klient PSA package includes:

  - **Survey_Email_Template** - Default survey invitation template
  - **Sample_Survey_Template_embedded_question** - Sample template with an embedded CSAT/NPS question

3. To create a custom template, clone one of the existing templates and modify the content as needed.

#### Regular Salesforce Email Templates (Standard Invitations)

Use standard Salesforce email templates (Classic or Lightning) when you do not need embedded questions in the email body. These templates simply include a link for the respondent to open the full survey.

#### Available Merge Fields

Klient PSA package merge fields available in survey email templates:

- Survey link URL
- Recipient token
- Survey name

Standard Salesforce merge fields are also supported:

- `{!Contact.FirstName}`, `{!Contact.LastName}`
- `{!Account.Name}`
- Any standard or custom field on the recipient Contact or related Account

![Screenshot of Visualforce email template editor showing Klient survey merge fields and standard Salesforce contact fields](https://klient.com/wp-content/uploads/2026/06/survey-email-template-merge-fields.png)

Step 6: Expose Send Survey Buttons (Optional) ▼

**Why:** The Send Survey buttons are not included on record pages by default. This step is required if you want users to manually send surveys from Project or Account records. If surveys are triggered via automation, this step can be skipped.

1. Navigate to the **Project** record page in **Lightning App Builder**.
2. Add the **Send Survey** button to the page actions.
3. Save and activate the page.
4. Repeat for the **Account** record page:

  - Open the Account record page in Lightning App Builder
  - Add the **Send Survey** button to the page actions
  - Save and activate

Step 7: Expose Form URL Fields (Optional - Upgrade) ▼

**Why:** This step enables the "Surveys as Forms" distribution method, which allows you to share a public URL for anonymous survey responses. Only needed for upgraded orgs; new installations include these fields by default.

1. Navigate to the **Klient Survey** (Krow__Survey__c) record page in **Lightning App Builder**.
2. Add the Form URL fields to the page layout.
3. Save and activate the page.

---

## 2. Permission Configuration

### User Permissions

Users who send and manage surveys need one of the following Permission Set Groups:

- **Klient User** - Standard access for sending surveys and viewing responses
- **Klient Admin** - Full access including survey creation and configuration

### Guest User Permissions

Guest users (survey respondents accessing via the public site) require:

- Klient PSA managed package license (Step 2)
- Krow__Krow_Guest_User permission set (Step 3)

### Object Permissions

| Object | Klient User | Klient Admin | Guest User |
| --- | --- | --- | --- |
| Krow__Survey__c | Read, Create | Read, Create, Edit, Delete | Read |
| Krow__Survey_Question__c | Read | Read, Create, Edit, Delete | Read |
| Krow__Survey_Response__c | Read, Create | Read, Create, Edit, Delete | Read, Create |
| Krow__Survey_Question_Response__c | Read | Read, Create, Edit, Delete | Read, Create |

---

## 3. Troubleshooting

| Issue | Cause | Solution |
| --- | --- | --- |
| Survey shows a blank page | Site Guest User is missing the Klient PSA managed package license | Follow **Step 2** to assign the Klient PSA license to the guest user |
| Send Survey button not visible | Button has not been added to the Lightning record page layout | Follow **Step 6** to add the Send Survey button via Lightning App Builder |
| Survey emails not being delivered | Salesforce email deliverability settings are restricted | Navigate to **Setup → Email → Deliverability** and set the access level to **All Email** |
| Permission error calling Survey API from Flow | User is missing required permissions, or the Flow references an incorrect API version | Verify the user has the **Klient User** permission set assigned. Confirm the Flow references the correct API version for the Klient PSA package |
| Question reorder is not saved, or Save returns a permission error | Reordering writes `Krow__Sequence__c` on every question, which requires Edit on `Krow__Survey_Question__c`. The **Klient User** permission set grants Read only | Grant **Edit** on `Krow__Survey_Question__c`, or have a **Klient Admin** perform the reorder |

---

## 4. Reporting on Survey Results

Survey data lands across four related objects, so any useful report spans more than one of them. This section covers the report types available to you, the scoring fields Klient PSA calculates for free, and a worked example you can build in about ten minutes.

### 4.1 Available Report Types

Klient PSA ships one purpose-built custom report type. Salesforce also auto-generates report types from the survey object relationships, and those are available as soon as the package is installed.

| Report Type | Objects Covered | Use It For |
| --- | --- | --- |
| **Surveys with Survey Responses with Survey Question Responses**<br>*(packaged)* | Survey → Response → Question Response | Any report that needs the individual answers: NPS, CSAT, ratings, verbatim comments. This is the one you will use most. |
| Klient Surveys with Klient Survey Responses | Survey → Response | Send volume, response rates, completion tracking. No answer-level detail. |
| Klient Surveys with Klient Survey Responses and Account | + Account | Rolling feedback up to the customer, with Account fields available for grouping and filtering. |
| Klient Surveys with Klient Survey Responses and Klient Project | + Klient Project | Feedback by engagement, with project fields such as Project Owner. |
| Klient Surveys with Klient Survey Responses and Contact | + Contact | Respondent-level analysis, including contact title or role. |
| Klient Surveys | Survey only | Survey inventory and view counts. |

**Tip:** Start from **Surveys with Survey Responses with Survey Question Responses** unless you only need send and response counts. The other report types cannot reach the answer values.

### 4.2 Scoring Fields You Get for Free

You do not need custom formula fields or a spreadsheet to calculate NPS or CSAT. Klient PSA calculates three classification fields on every `Krow__Survey_Question_Response__c` record. Each returns 1 or 0, so summing them in a report gives you counts you can use directly.

| Field | Question Type | Returns 1 When |
| --- | --- | --- |
| `Krow__Promoter__c` | NPS | Rating is 9 or 10 |
| CSAT | Rating is 4 or above |  |
| `Krow__Detractor__c` | NPS | Rating is 6 or below |
| CSAT | Rating is 3 or below |  |
| `Krow__Passive__c` | NPS | Rating is 7 or 8 |
| CSAT | Never — every CSAT rating classifies as either a Promoter or a Detractor |  |
| Text, Emoji, Radio, Checkbox | **Always** — see the warning below |  |

The answer itself is stored in one of three fields, depending on the question type:

| Field | Populated By |
| --- | --- |
| `Krow__Rating__c` | CSAT and NPS — the numeric value selected. Emoji questions are also rating-style and populate this field; confirm the stored values in your own org before reporting on them. |
| `Krow__Text_Response__c` | Text |
| `Krow__Picklist_Response__c` | Radio and Checkbox (stored as `Picklist` and `MultiPicklist` in the Question Type field) |

**Important — read this before building any scoring report.** Promoter and Detractor only evaluate NPS and CSAT questions. For Text, Emoji, Radio, and Checkbox answers both return 0 — which makes **Passive return 1**. Because a survey record produces one Question Response row per question per respondent, an NPS survey that also asks a free-text follow-up generates one inflated Passive row for every real NPS answer.

The effect is large. On a real 2,367-response NPS question with a single Text follow-up, the unfiltered report returns 3,293 Passives instead of 925 and reports an NPS of **28% instead of 55%**.

**The only reliable fix is to filter the report to one specific question** using `Survey Question: Survey Question ID` (see 4.3, step 4). Filtering by `Survey: Survey Type` is *not* sufficient — see the note below.

**Do not rely on Survey Type as a filter.** `Krow__Survey_Type__c` on the Survey record looks like the natural way to isolate NPS data, but it fails twice over:

- It is not set by the Survey Builder, so it is blank on most surveys unless someone populates it by hand.
- It tags the *survey*, not the question. An NPS-typed survey still contains its Text, Radio, and CSAT questions, so their answers stay in the report and the Passive inflation above still applies.

Use it to narrow a report if you like, but always pair it with a Survey Question ID filter.

**Note:** The CSAT thresholds are fixed at the 5-point scale. If you set a CSAT question's **Rating Scale** to anything other than 5, these fields still classify against the 5-point boundary — on a 10-point scale a rating of 5 would count as a Promoter. For non-standard scales, summarize `Krow__Rating__c` as an average instead of using the classification fields.

### 4.3 Worked Example: NPS by Account, This Quarter

This is the report most teams want first — one NPS number per customer, trending by quarter, with the ability to drill into who said what.

1. **Create the report.** Go to **Reports → New Report** and choose **Surveys with Survey Responses with Survey Question Responses**.
2. **Set the date range.** Set the date field to **Survey Question Response: Created Date** and the range to **Current FQ**. The answer's created date is when the respondent submitted, which is what you want to trend on — not when the survey was built.
3. **Filter to completed responses.** Add `Survey Response: Status equals Completed` so partially-saved form responses do not skew the score.
4. **Filter to the one NPS question.** This step is not optional — skip it and your score will be roughly half of the real number (see the warning in 4.2). This report type does not expose Question Type, so filter on the question's auto-number instead: add `Survey Question: Survey Question ID equals SQ-079`, substituting your own.

  - To find the auto-number, build a throwaway tabular report on this same report type with **Survey Question ID** and **Rating** as columns and no filters. Your NPS question is the one whose ratings span 0 to 10.
  - If you run more than one NPS survey and want them scored separately, also add `Survey: Survey Name equals [your survey]`.
  - If you rebuild the survey each cycle, the new question gets a new auto-number — use *equals* with multiple values, or an *in* filter listing each cycle's SQ number.

5. **Group the rows.** Group by **Survey Response: Account > Account Name**. To see the trend, add **Survey Question Response: Created Date** as a second grouping and set it to **Calendar Quarter**.
6. **Add the columns and summarize them.** Add `Promoter`, `Passive`, and `Detractor`, each summarized as **Sum**. Add `Rating` summarized as **Average**. Turn on **Record Count**.
7. **Add the NPS summary formula.** Create a summary formula with format **Percent**, 0 decimal places, displayed at **All summary levels**:

```
(Krow__Survey_Question_Response__c.Krow__Promoter__c:SUM -
Krow__Survey_Question_Response__c.Krow__Detractor__c:SUM)
/ RowCount
```

That is Promoters minus Detractors over total responses — the standard NPS calculation, now computed for you per account and per quarter.
8. **Add detail columns for drill-down.** Add Contact Name, Rating, and Text Response so you can read the verbatim comment sitting behind a low score. Note that **Question Text is not available in this report type** — only **Survey Question ID** (the SQ auto-number) and **Survey Question: Category** (Quality, Schedule, Budget, Performance). Add Category if your questions are tagged, since it reads far better than an auto-number.
9. **Save and chart it.** Save to a shared folder, then add a chart — a vertical bar of the summary formula grouped by account, or a line grouped by quarter.

**Tip:** Swap the Account grouping for **Survey Response: Klient Project > Project Name** to score delivery instead of the relationship. Use the *...and Klient Project* report type if you also need project fields such as Project Owner or Practice.

### 4.4 Other Reports Worth Building

| Report | Report Type | How to Build It |
| --- | --- | --- |
| Response rate by survey | Klient Surveys with Klient Survey Responses | Build as a matrix. Group rows by Survey Name and columns by Status (Sent / Draft / Completed). Completed over total is your response rate. |
| CSAT trend by project | Surveys with ... Question Responses | Filter to your CSAT question by **Survey Question ID** (not Question Type — it is not available). Group by Project Name, then by Created Date set to Calendar Month. Summarize Rating as Average. |
| Verbatim comments | Surveys with ... Question Responses | Filter Text Response not equal to blank. Group by Account. Add Contact Name, Question Text, and Text Response as columns, sorted newest first. |
| Non-respondents to chase | Klient Surveys with Klient Survey Responses | Filter Status equals Sent and Created Date before Last 7 Days. Group by Project Owner so each PM gets their own follow-up list. |
| Scheduler health | Klient Surveys with Klient Survey Responses | Filter Klient Survey Schedule not equal to blank and group by it. Confirms automated sends are firing at the cadence you configured. |
| Weakest questions | Surveys with ... Question Responses | Build as a matrix. Group rows by **Survey Question: Category** (or Survey Question ID) and columns by Rating. Question Text is not available in this report type, so tag your questions with a Category to keep this readable. |
| Email vs. public-form responses | Klient Surveys with Klient Survey Responses | Group by **Survey Link Type** to split Distribution Link (public form) from Survey Link (emailed). This field is only available in the two-object report type, not the packaged three-object one. |

### 4.5 Reporting Gotchas

| Symptom | Cause | Fix |
| --- | --- | --- |
| Passive count is far too high, and NPS looks about half what you expect | Text, Emoji, Radio, and Checkbox answers all evaluate to Passive = 1, and the report returns one row per question per respondent | Filter to a single question with `Survey Question: Survey Question ID`. Question Type is not available in this report type, and Survey Type is not sufficient |
| Cannot find Question Type, Question Text, or Survey Link Type in the field list | The packaged report type surfaces only two fields through the Survey Question lookup: Survey Question ID and Category | Filter and group on Survey Question ID or Category. For Survey Link Type, use the *Klient Surveys with Klient Survey Responses* report type instead |
| Survey Type filter returns nothing, or does not isolate NPS answers | Survey Type is not populated by the Survey Builder and tags the survey rather than the question | Set it manually if you want it for convenience, but always filter on Survey Question ID for scoring |
| NPS or CSAT looks wrong on a non-standard scale | Promoter and Detractor thresholds are fixed at the 0-10 NPS and 5-point CSAT boundaries | Average `Krow__Rating__c` instead, or keep CSAT questions on the 5-point scale |
| Score drops while a survey is still in flight | Draft (partially auto-saved) form responses are being counted | Filter Survey Response: Status equals Completed |
| Account column is blank | The survey was sent from a Project, so only the Project lookup is populated | Group by Klient Project instead, or report on the Account via the project |
| Row count is higher than the number of respondents | This report type returns one row per question per respondent, not one per respondent | Use *Klient Surveys with Klient Survey Responses* for respondent counts, or filter to a single question |
| Email and public-form responses are mixed together | Both land on the same object, and Survey Link Type is absent from the packaged report type | Switch to the *Klient Surveys with Klient Survey Responses* report type, where **Survey Link Type** is available |

---

## 5. Deployment Checklist

### Pre-Deployment

-  Salesforce Site created and active (Step 1)
-  Guest User has Klient PSA license (Step 2)
-  Guest User permissions configured (Step 3)
-  Survey Site URL custom setting configured (Step 4)
-  Email templates ready (Step 5)

### Testing

-  Send a test survey and confirm the email is delivered
-  Open the survey link and verify the page loads (not blank)
-  If using embedded questions, verify the CSAT/NPS/Radio/Emoji renders in the email body
-  Submit a test response and verify it appears on the Krow__Survey_Response__c record

### Go-Live

-  Deploy configuration to production
-  Train users on sending surveys (share the Quick Start Guide)
-  Confirm production email deliverability is set to All Email
-  Build and share at least one results report (see **Section 4**) so feedback is visible from day one
