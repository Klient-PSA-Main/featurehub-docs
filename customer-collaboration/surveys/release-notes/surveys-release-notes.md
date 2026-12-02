---
title: "Surveys - Release Notes"
type: "Release Notes"
feature: "Surveys"
category: "Customer Collaboration"
published: "2026-07-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PNNKA2"
keywords: "surveys, CSAT, NPS, emoji, customer feedback, Salesforce, release notes"
---

# Surveys - Release Notes

> Release notes for Klient PSA Surveys — collect customer feedback with CSAT, NPS, Emoji, and text surveys directly from Salesforce projects and accounts.

*Release Notes · [Surveys](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PNNKA2)*

---

Release Notes

# Surveys

Collect customer feedback directly from Salesforce projects and accounts

Klient Surveys lets your team gather structured feedback from customers without leaving Salesforce. With six question types, embedded email responses, and public form URLs, you can capture insights at every stage of a project.

 6 Question Types

 4 Distribution Methods

✓ Real-time Tracking

## Key Capabilities

### Six Question Types

Build surveys using CSAT stars, NPS scale, Emoji, free-text, radio buttons, and checkboxes. Each type is purpose-built to capture specific feedback formats, from quick sentiment scores to detailed open-ended responses.

### Embedded Email Questions

CSAT, NPS, Radio and Emoji questions render directly inside the survey invitation email. Recipients can respond with a single click, significantly increasing response rates.

### Surveys as Forms

Generate a public URL that renders your survey as a web form. Responses auto-save as recipients progress, so they can close the browser and resume later without losing their answers.

### Distribution URL

Generate a shareable survey link with one click. Share it through any channel, including chat, social media, or internal tools, to reach respondents beyond email.

### Response Tracking

Monitor response statuses in real time, drill into individual answers at the question level, and resend invitations to non-respondents, all from within Salesforce.

## Survey Builder

The Survey Builder provides a guided interface for creating and configuring surveys:

- **Create surveys** from the Configure Survey tab.
- **Six question types:** CSAT (star rating), NPS (0-10 scale), Emoji (sentiment icons), Text (open-ended), Radio (single select), and Checkboxes (multi-select).
- **Branding options:** Customize your survey appearance with company logo, colors, and welcome/thank-you messages.
- **Embedded question configuration:** Select which CSAT or NPS question to embed directly in the invitation email for one-click responses.

![Screenshot of Survey Builder showing Add Question interface with CSAT, NPS, Emoji, Text, Radio, and Checkbox type options](https://klient.com/wp-content/uploads/2026/06/survey-builder-question-types.png)

## Survey Distribution

Klient provides multiple methods to get surveys in front of your audience:

- **Send from Project or Account:** Launch surveys directly from a Krow__Project__c or Account record to target the right audience.
- **Email templates:** Use customizable Salesforce email templates for survey invitations with merge fields for personalization.
- **Distribution URL:** Generate a shareable link from the Krow__Survey__c record to distribute through any channel.
- **Surveys as Forms (v50.11):** Enable the Form URL on a survey to create a public, resumable web form that auto-saves responses.

![Screenshot of Klient Surveys list view displaying multiple surveys with CSAT, NPS, and Emoji question types](https://klient.com/wp-content/uploads/2026/06/klient-surveys-list-view-overview.png)

## Response Management

Track and analyze every response from within Salesforce:

- **Response records:** Each Krow__Survey_Response__c record captures the respondent, submission date, and completion status.
- **Response statuses:** Track whether a survey was sent, opened, in progress, or completed.
- **Question-level answers:** Drill into individual Krow__Survey_Answer__c records to see exactly how each question was answered.
- **Resend invitation:** Re-send survey invitations to contacts who have not yet responded.

![Screenshot of a Klient Survey rendered as a web form with auto-save progress indicator and public URL](https://klient.com/wp-content/uploads/2026/06/klient-survey-as-form-public-url.png)

## Upgrade Considerations

Review the following items when upgrading from a previous version of Klient PSA:

- **Expose Send Survey buttons:** If upgrading from an older version, use Lightning Page Builder to add the Send Survey action buttons to your Project and Account page layouts.
- **Expose Form URL fields:** To use Surveys as Forms, add the Form URL fields to your Krow__Survey__c record page layout via Lightning Page Builder.
- **Verify Survey Site URL:** After upgrading, confirm the Survey Site URL custom setting is correctly configured. Navigate to Setup, search for Custom Settings, and verify the Klient Survey Site URL value matches your community or site URL.

## Documentation

- [Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Surveys&tab=quickstart)
- [Feature Reference Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Surveys&tab=reference)
- [Admin Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Surveys&tab=admin)
