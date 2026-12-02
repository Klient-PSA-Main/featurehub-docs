---
title: "Create and Share a Project Status Report"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJPrCAO"
keywords: "project health report, send project update to client, status report pdf, weekly project summary, share project progress with customer, project snapshot, email status report, executive project summary, project reporting for stakeholders, download project report, rag status report, project overview export"
---

# Create and Share a Project Status Report

> Use the Project Status Report to share your information about your project with customers and external stakeholders.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJPrCAO)*

---

##### Table Of Contents

- [Overview](#KHfACAzMvp4)
- [Prerequisites](#KHfACAqfhlc)

  - [Required Version](#KHfACAxvOt8)
  - [User Permissions](#KHfACAfQMVM)
  - [Existing Data](#KHfACA9oJB9)

- [Generate the Project Status Report](#KHfACALdU1I)

  - [Preview the Report](#KHfACAnFI3B)
  - [Save or Download the Report](#KHfACAOYmzV)

- [Understanding the Project Status Report](#KHfACAmVJru)

  - [Project Header Fields](#KHfACAxOpbi)
  - [Project Summary Fields](#KHfACAwl6eK)
  - [Weekly Tasks](#KHfACApFQ3x)
  - [Milestone Tasks](#KHfACA14qIK)
  - [Issues and Risks](#KHfACAAY8VG)

- [Related articles](#KHfACA5vOys)

---

# Create and Share a Project Status Report

# Overview

The Project Status Report provides you with a snapshot of your project’s current state that can easily be shared with team members and external stakeholders.

# Prerequisites

## Required Version

The Project Status Report is available on all Klient Versions. However, some elements presented in this article may not be available on versions prior to **Klient v48.3**. See the **Notes for earlier Klient versions** below for more details.

## User Permissions

The Project Status Report is accessible to users in all 4 default Klient Permission Set Groups.

## Existing Data

In order to view the Project Status Report, you need access to a **Klient Project**.

# Generate the Project Status Report

The Project Status Report can be generated from a Klient Project’s detailed page. You can preview the report in your browser or download it as a PDF file.

## Preview the Report

To preview the Project Status Report, simply open the desired Klient Project and click Project Status Report in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rf8dH&d=%2Fa%2F4z000000Luxx%2F2zMhc_1_R3EawG2NJrzDD28aG6qPalBa4S9uh3AtF60&asPdf=false)

> **Note for earlier Klient versions:** In Klient version 47 and prior, scroll down to the Configuration section of the page and click **View Project Status Report** to preview the report.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rf8dR&d=%2Fa%2F4z000000Luy2%2FH.Wz9zF346TepqFN4XZ7ttR18e4SuRq1Q7T_4cHPFjE&asPdf=false)

​

The report will open in a new tab:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rf8dW&d=%2Fa%2F4z000000Luy7%2FCgcTIucie4UI8r3vm28a27xJ6w0uYi02XyF9jkumZbE&asPdf=false)

​

The Preview function always presents the real-time status of the project. The report in its current state will not be saved unless you do so manually.

## Save or Download the Report

Generating a Project Status PDF report is a great way to get an overview of the project at a specific point in time. You can share it with team members and even external customers and stakeholders to keep everyone up to date.

There are three buttons in the report preview header:

!

Click the **Email button** to send the report PDF by email:

1. In the popup window, select an **email template**.

  1. For more details about email templates, read [Create an Email Template](https://help.salesforce.com/s/articleView?id=sf.email_create_a_template.htm&type=5) n the Salesforce support site.

2. Under **Contacts**, click on the desired recipient and use the arrows to add them to the **Selected Contacts** list. You can add as many contacts as you need.
3. If you wish to send the report to other recipients, type their address in the **Additional Email** field.
4. Click **Next**.
5. In the next screen, review the message, make changes as required, then click **Send**.

  - ***Note:** By default, the **From** field is automatically populated with the address defined as your **Organization-Wide Address**. Read [Organization-Wide Email Addresses](https://help.salesforce.com/s/articleView?id=sf.orgwide_email.htm&type=5) on the Salesforce support site to learn more. *

The Project Status Report will be sent to the selected contacts as a PDF attachment to the selected email template. It will also be added to the Klient Project record’s related files.

> **Note for earlier Klient versions:** The Email feature of the Project Status Report Preview page is only available as of Klient version 48.3.

Click the **Save to Files** button to add the report PDF to the Klient Project’s related files. It will then be visible by all users who have access to the Klient Project record.

Click the **Download** button to save the report PDF on your device, where you will be able to send it to anyone who does not have access to your Klient environment.

The default name for the report PDF is: **[Klient Project Name] - YYYY-MM-DD HH_mm_ss**, where the timestamp represents the time at which the report was created.

​

> **Note for earlier Klient versions:** In Klient version 47 and prior, you can generate the Project Status Report PDF by clicking the **Project Status** button in the Project page toolbar.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rf8dg&d=%2Fa%2F4z000000LuyH%2FMqPIzYwi..T9QIMZFwkugK4RPDm3EhCqi_Hevuuk14Q&asPdf=false)

#
Understanding the Project Status Report

> **Note: **The elements presented in this section reflect Klient’s default settings. Customizations added by your organization will not be shown here.

​

The Project Status Report displays data from the corresponding Klient Project record’s fields.

While the **Project Header** and **Project Summary** sections described below are always visible, the following **Weekly Tasks**, **Milestone Tasks**, **Issues** and **Risks** sections only appear in the report if at least one relevant record exists within the Klient Project.

## Project Header Fields

- % Complete
- Project Status
- Project Start Date
- Project End Date *(displayed as “Planned Completion”)*

##
Project Summary Fields

- Project Name
- Owner *(displayed as “Project Manager”)*
- Account
- Description
- Billable Amount (Logged)
- Baseline Revenue
- Billable Hours
- Estimated Hours
- Project Health Indicator
- Budget Status Indicator
- Schedule Status Indicator
- Scope Status Indicator
- Note

The **Note** field is specifically designed to add a message to customers and stakeholders on the Project Status Report. It is an RTF field that supports text formatting, images and URLs. To add a note, simply enter it from the Klient Project’s detailed page, in the **Project Status** tab, under **Project Status Notes**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rf8dl&d=%2Fa%2F4z000000LuyM%2FyJTOsUAfRATzFXUfSsS9v8cClLDfONtSwmjFyfHsqOw&asPdf=false)

​Also keep in mind that images you add in the Note field (or any other Rich Text field) must have a **maximum width of 700px**, otherwise they will appear truncated on the PDF.

> **Note for earlier Klient versions:** In Klient version 47 and prior, the Notes field is found in the **Configuration** section of the Klient Project details.

​

The following components will only appear in the report if at least one relevant record exists within the Klient Project.

## Weekly Tasks

There are three weekly task components:

- Last Week’s Completed Tasks
- This Week’s Tasks
- Next Week’s Tasks

Each one shows a list of all Task Assignments within the project that were scheduled (or completed in the case of Last Week) for the corresponding week.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rf8dm&d=%2Fa%2F4z000000LuyN%2FbsGrgLId7JZt7NnPHPw5Dogdv1gtWOAT0Fir3R_OP5c&asPdf=false)

##
Milestone Tasks

In this component, you can see a list of the project’s **Milestone tasks** and their respective status:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rf8dv&d=%2Fa%2F4z000000LuyR%2Fun7QJl6R0NtddrpG1hvy3n_XSIApvnGX.KLJjzlFbs8&asPdf=false)

##
Issues and Risks

These two components display a list of all **Issue** and **Risk** records related to the Klient Project:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rf8e5&d=%2Fa%2F4z000000LuyW%2Fg9j3s4wVb.7SoYrS8UZHHsSkbSfoyHt.Xb0cbtdV5xw&asPdf=false)

#
Related articles

Configure the Project Status Report
