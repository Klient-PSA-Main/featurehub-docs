---
title: "New Project Page - Release Notes"
type: "Release Notes"
feature: "New Project Page"
category: "Project Management"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095N3KAI"
keywords: "new project, project creation, Klient PSA, Salesforce project, project form, project template"
---

# New Project Page - Release Notes

> Release notes for the New Project Page feature in Klient PSA, providing streamlined project creation with customizable fields, contributor assignment, and template import.

*Release Notes · [New Project Page](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095N3KAI)*

---

Baseline Release

# New Project Page

A streamlined project creation experience with customizable fields, contributor assignment, and template import

#### What's New

The New Project Page provides a centralized form for creating projects in Klient PSA. It supports customizable fields via the Project_Details field set, contributor assignment with typeahead search across Krow__Project_Resources__c records, Queues, and Krow__Team__c records, and one-click template import through the Project Import Wizard.

3

Access Points

2

Field Modes

1

Click Template Import

## New Project Page: Streamlined Project Creation

### New Project Page: Create Projects with Smart Defaults and Templates

**Description:** The New Project Page is accessible from three entry points: the Klient Projects tab (New Project button), the Global Quick Action (available from any record page), and the Krow__Project__c Related List on Account or Opportunity records. The form centers on a required Project Name field (maximum 70 characters) and a Project Owner lookup. Contributors can be assigned using a typeahead search that queries across Krow__Project_Resources__c records, Queues, and Krow__Team__c records, with an option to include community portal users and to send email notifications to assigned contributors. The page supports two dynamic field modes: Field Set mode uses the Project_Details field set on Krow__Project__c to display a uniform form for all users, while Record Type mode (enabled via the Enable_Record_Types__c setting on Krow__Krow_Configuration__c) uses Salesforce page layouts for record-type-specific field arrangements. The Project Import Wizard button allows users to select an existing project template and populate the form with template values; any values entered on the form will override inherited template defaults. Template field inheritance is governed by the Project_Clone field set on Krow__Project__c.

![Klient PSA New Project page with the Project Name, Project Owner and Project Team fields and the Save button highlighted](https://klient.com/wp-content/uploads/2026/07/new-project-page-r1-form-core-fields.png)

#### Key Capabilities

#### Multiple Access Points

Access the New Project Page from the Klient Projects tab via the New Project button, from any record page using the Global Quick Action, or from the Krow__Project__c Related List on Account and Opportunity records.

#### Smart Contributor Assignment

Assign project contributors using typeahead search that queries Krow__Project_Resources__c records, Queues, and Krow__Team__c records. Optionally include community portal users with the Show Community Users toggle and send email notifications to assigned contributors.

#### Customizable Form Fields

Two modes are available: Field Set mode uses the Project_Details field set on Krow__Project__c for a uniform form across all users, while Record Type mode uses Salesforce page layouts to display record-type-specific fields. Record Type mode is activated via the Enable_Record_Types__c setting on Krow__Krow_Configuration__c.

#### One-Click Template Import

Use the Project Import Wizard button to select from existing project templates and populate the form with template values. Field values entered on the form override template defaults. Template field inheritance is controlled by the Project_Clone field set on Krow__Project__c.

#### Access

App Launcher > Klient Projects > New Project button, or use the Global Quick Action from any record page

## Features by Category

### Project Creation

| Feature | Description |
| --- | --- |
| **Project Name** | Required field, maximum 70 characters. Maps to the Name field on Krow__Project__c. |
| **Project Owner** | Lookup field to assign the project manager (OwnerId on Krow__Project__c) |
| **Contributors** | Typeahead search across Krow__Project_Resources__c records, Queues, and Krow__Team__c records for assigning project team members |
| **Show Community Users** | Toggle to include community portal users in the contributor typeahead search results |
| **Notify by Email** | Option to send email notifications to contributors when they are assigned to the project |

### Form Configuration

| Feature | Description |
| --- | --- |
| **Field Set Mode** | Uses the Project_Details field set on Krow__Project__c to display a uniform set of fields for all users. Default fields include Account, Project Type, Billing Type, Billable, Rate Card, Currency, Start Date, End Date, Status, Description, Estimated Hours, Expected Revenue, Budget, Scheduling Mode, Global Project, Completion Method, and Bottom-Up Planning. |
| **Record Type Mode** | Uses Salesforce page layouts for record-type-specific forms. Activated by enabling the Enable_Record_Types__c setting on Krow__Krow_Configuration__c. Supports dependent picklists and record type selection. |
| **Dependent Picklists** | Full support for controlling and dependent field relationships on the project creation form |
| **Project Import Wizard** | Import from project templates with field inheritance via the Project_Clone field set on Krow__Project__c. Supports cloning of tasks, task teams, project sections, and task parent-child relationships from the selected template. |

## Documentation

The following documentation is available for New Project Page:

- **Quick Start Guide** -- Get started creating projects in minutes
- **Feature Reference Guide** -- Comprehensive documentation of all capabilities
- **Admin Guide** -- Field set configuration, permissions, and troubleshooting
