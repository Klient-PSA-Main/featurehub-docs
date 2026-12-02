---
title: "Onboarding Wizard - Feature Reference"
type: "Feature Reference"
feature: "Onboarding Wizard"
category: "Klient PSA Basics"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PteKAE"
keywords: "onboarding wizard reference, Klient PSA configuration, PSA setup steps, organization setup, project roles, rate cards, work schedules, billing types"
---

# Onboarding Wizard - Feature Reference

*Feature Reference · [Onboarding Wizard](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PteKAE)*

---

Feature Reference

# Onboarding Wizard

Comprehensive documentation for all Onboarding Wizard capabilities organized by category.

Getting Started [Welcome Screen & Get Started](#1-1) [CSV Template Download](#1-2) [Progress Bar & Navigation](#1-3) [Advisory Bar](#1-4)

Mandatory Configuration [Organization Setup](#2-1) [Billing Types](#2-2) [Project Roles](#2-3) [Project Resources](#2-4) [Work Schedules](#2-5)

Optional Configuration [Holiday Schedules & Dates](#3-1) [Currency](#3-2) [Practices](#3-3) [Regions](#3-4) [Locations](#3-5) [Rate Cards](#3-6) [Time Off Types](#3-7) [Expense Types](#3-8) [Skills & Certifications](#3-9) [Proficiency Ratings](#3-10)

Review & Completion [Configuration Review Page](#4-1) [Ongoing Data Maintenance](#4-2) [Completion Screen](#4-3)

Bulk Import [CSV to DataTable Import](#5-1)

---

### F1. Onboarding Wizard full interface with Advisory Bar and progress tracking

App Launcher → Klient Config → Onboarding Wizard

![Screenshot of complete Klient PSA Onboarding Wizard interface showing step navigation, Advisory Bar panel, and progress indicator](https://klient.com/wp-content/uploads/2026/07/onboarding-wizard-full-interface-advisory-bar-scaled.png)

## Getting Started

### 1.1 Welcome Screen & Get Started

#### What It Does

Displays the Onboarding Wizard entry point with a welcome message, lists mandatory and optional configuration steps, provides a CSV template download link, and features a prominent "Get Started" button to begin the setup process.

#### Who It's For

Salesforce administrators and implementation consultants setting up Klient PSA for the first time.

#### Why Use It

Provides a clear overview of the entire onboarding process so you can plan your configuration approach before starting.

#### How to Use It

1. Navigate to the App Launcher and open **Klient Config**.
2. Select **Onboarding Wizard** from the navigation.
3. Review the list of mandatory and optional steps displayed on the welcome screen.
4. Click the **Get Started** button to begin configuration.

#### Tips

- Review all mandatory and optional steps before clicking Get Started to plan your configuration order.
- Download the CSV templates from the welcome screen if you plan to import data in bulk.

### 1.2 CSV Template Download

#### What It Does

Provides a downloadable collection of CSV templates for bulk importing Organizations, Practices, Regions, Locations, Project Roles, Rate Cards, Skills, Time Off Types, and Work Schedules.

#### Who It's For

Administrators who have existing configuration data to import in bulk rather than entering records one by one.

#### Why Use It

Saves significant time when migrating from another system or setting up a large volume of configuration records.

#### How to Use It

1. On the welcome screen, locate the CSV template download link.
2. Click the link to download the template collection.
3. Open the CSV files and populate them with your organization's data.
4. Use the CSV to DataTable Import tool within each wizard step to upload the completed files.

#### Tips

- Templates are available for: Organizations, Practices, Regions, Locations, Project Roles, Rate Cards, Skills, Time Off Types, and Work Schedules.
- Follow the column format in each template exactly to avoid import errors.

### 1.3 Progress Bar & Navigation

#### What It Does

Displays a visual progress indicator showing your completion percentage across all wizard steps, with "Back" and "Next" navigation buttons. Each step shows its completion status.

#### Who It's For

All users working through the onboarding process who need to track their progress and navigate between steps.

#### Why Use It

Keeps you oriented within the multi-step wizard and lets you move freely between completed and upcoming configuration steps.

#### How to Use It

1. Observe the progress bar at the top of the wizard to see your overall completion percentage.
2. Click **Next** to advance to the following step.
3. Click **Back** to return to the previous step.
4. Review the completion status indicator on each step to identify which steps are finished.

#### Tips

- You do not need to complete steps in order; use the navigation to skip optional steps and return later.
- The progress bar updates in real time as you complete each step.

### 1.4 Advisory Bar

#### What It Does

A collapsible right-side panel providing contextual help articles, video tutorials, and a "Contact Advisor" option. Toggled via a button, with the default tab set to "recipes."

#### Who It's For

Users who need guidance or additional context while configuring a specific wizard step.

#### Why Use It

Delivers in-context help without leaving the wizard, reducing the need to search external documentation or contact support.

#### How to Use It

1. Click the Advisory Bar toggle button on the right side of the wizard.
2. Browse the default "recipes" tab for step-specific guidance.
3. Switch tabs to access help articles or video tutorials.
4. Use the **Contact Advisor** option if you need personalized assistance.
5. Click the toggle button again to collapse the panel and return to full-width view.

#### Tips

- The Advisory Bar content updates based on which wizard step you are currently viewing.
- Collapse the panel when you need more screen space for data entry.

## Mandatory Configuration

### 2.1 Organization Setup

#### What It Does

Configures your company entities and business units by creating Krow__Organization__c records. Organizations are the top-level grouping for projects, resources, and billing.

#### Who It's For

Administrators responsible for defining the company structure within Klient PSA.

#### Why Use It

Organizations are a mandatory foundation that all other configuration depends on. Projects and resources must be assigned to an organization.

#### How to Use It

1. Navigate to the Organization Setup step in the wizard.
2. Click **New** to create a new organization record.
3. Enter the organization name and any required details.
4. Click **Save** to create the record, or **Save & Next** to save and advance.
5. Repeat to add additional organizations as needed.

#### Tips

- You can import organizations in bulk using the CSV template and the CSV to DataTable Import tool.
- At least one organization is required before proceeding to other mandatory steps.

### 2.2 Billing Types

#### What It Does

Defines the billing methods available for projects, such as Time & Materials, Fixed Price, and other billing models. Creates Krow__Billing_Type__c records.

#### Who It's For

Administrators and finance leads who need to configure how projects will be billed to clients.

#### Why Use It

Billing types are mandatory and determine how time and expenses are invoiced on projects.

#### How to Use It

1. Navigate to the Billing Types step in the wizard.
2. Select the billing methods your organization uses (e.g., Time & Materials, Fixed Price).
3. Click **Save & Next** to confirm your selections and proceed.

#### Tips

- You can add additional billing types later as your business needs evolve.
- Most implementations start with Time & Materials and Fixed Price as a minimum.

### 2.3 Project Roles

#### What It Does

Creates role types used for project assignments, such as Senior Consultant, Developer, Project Manager, and others. Stores records as Krow__Krow_Role__c.

#### Who It's For

Administrators and resource managers defining the roles that team members will fill on projects.

#### Why Use It

Project roles are mandatory for resource planning, scheduling, and rate card assignment. They determine how team members are staffed on projects.

#### How to Use It

1. Navigate to the Project Roles step in the wizard.
2. Click **New** to add a new role.
3. Enter the role name (e.g., Senior Consultant, Developer, PM).
4. Click **Save** to create the role, or **Save & Next** to save and continue.
5. Repeat for each role your organization requires.

#### Tips

- Use the CSV template to bulk import roles if you have many to create.
- Project Roles can be maintained after initial onboarding via the Klient Config app.

### 2.4 Project Resources

#### What It Does

Adds team members to Klient PSA, assigns them roles, and configures their profiles. Creates Krow__Project_Resources__c records linking users to the system.

#### Who It's For

Administrators setting up the team members who will be scheduled, assigned to projects, and track time.

#### Why Use It

Resources are the people who do the work. Without project resources, you cannot assign team members to projects or track their time and utilization.

#### How to Use It

1. Navigate to the Project Resources step in the wizard.
2. Click **New** to add a new resource.
3. Select a Salesforce user and assign a default role.
4. Configure the resource profile details as needed.
5. Click **Save** to create the resource record.
6. Use **Back to List** to return to the resource list and add more.

#### Tips

- Ensure Project Roles are created before adding resources, as each resource needs a default role assignment.
- Resources can also be linked to Work Schedules and Locations for accurate capacity planning.

### 2.5 Work Schedules

#### What It Does

Defines standard working hours and schedule patterns for your organization. Creates Krow__Work_Schedule__c records that determine resource availability.

#### Who It's For

Administrators configuring the default and custom work schedules that govern resource capacity.

#### Why Use It

Work schedules are mandatory for accurate resource planning and utilization calculations. They define how many hours per day and which days each resource is available.

#### How to Use It

1. Navigate to the Work Schedules step in the wizard.
2. Click **New** to create a new schedule.
3. Define the schedule name and the working hours for each day of the week.
4. Click **Save** to create the schedule.
5. Assign the schedule to resources during resource setup or later via the resource record.

#### Tips

- Create a standard 40-hour schedule first, then add variations for part-time or regional differences.
- Use the CSV template to bulk import work schedules if you have multiple patterns to configure.

## Optional Configuration

### 3.1 Holiday Schedules & Dates

#### What It Does

Defines corporate holiday schedules (Krow__Holiday_Schedule__c) and individual holiday dates (Krow__Holiday_Dates__c) so that resource availability automatically excludes non-working days.

#### Who It's For

Administrators managing regional or company-wide holiday calendars.

#### Why Use It

Ensures resource capacity and project scheduling accurately reflect days when team members are unavailable due to holidays.

#### How to Use It

1. Navigate to the Holiday Schedules & Dates step in the wizard.
2. Click **New** to create a holiday schedule (e.g., "US Holidays 2026").
3. Add individual holiday dates to the schedule.
4. Click **Save** to confirm each entry.
5. Assign the holiday schedule to the appropriate resources or organizations.

#### Tips

- Create separate schedules for each region or country if your team spans multiple geographies.
- Holiday schedules can be maintained after onboarding via the Klient Config app.

### 3.2 Currency

#### What It Does

Configures multi-currency support for Klient PSA. The wizard auto-detects whether your Salesforce org has multi-currency enabled and presents the appropriate configuration options.

#### Who It's For

Administrators in organizations that operate in multiple currencies for billing and rate cards.

#### Why Use It

Enables accurate billing and financial reporting across different currencies when your organization serves international clients.

#### How to Use It

1. Navigate to the Currency step in the wizard.
2. The wizard auto-detects your org's multi-currency setting.
3. If multi-currency is enabled, review and confirm the active currencies.
4. Click **Save & Next** to proceed.

#### Tips

- Multi-currency must be enabled at the Salesforce org level before the wizard can configure it for Klient PSA.
- This step appears only when multi-currency is detected in your org.

### 3.3 Practices

#### What It Does

Creates business practices or department records (Krow__Practice__c) used for categorizing projects and resources by functional area.

#### Who It's For

Administrators in organizations that group work by practice areas such as Consulting, Development, or Advisory.

#### Why Use It

Enables reporting and resource filtering by practice area, supporting better utilization analysis and project categorization.

#### How to Use It

1. Navigate to the Practices step in the wizard.
2. Click **New** to add a practice.
3. Enter the practice name and details.
4. Click **Save** to create the record.
5. Repeat for each practice area in your organization.

#### Tips

- Use the CSV template to bulk import practices if you have many to create.
- Practices are optional but recommended for organizations with multiple service lines.

### 3.4 Regions

#### What It Does

Defines geographic regions (Krow__Region__c) used for categorizing projects, resources, and reporting by geography.

#### Who It's For

Administrators in organizations that operate across multiple geographic regions.

#### Why Use It

Supports regional reporting, resource allocation by geography, and region-specific rate cards.

#### How to Use It

1. Navigate to the Regions step in the wizard.
2. Click **New** to add a region.
3. Enter the region name (e.g., North America, EMEA, APAC).
4. Click **Save** to create the record.
5. Repeat for each geographic region.

#### Tips

- Use the CSV template to bulk import regions.
- Align region names with your organization's existing geographic structure for consistency.

### 3.5 Locations

#### What It Does

Creates office and work location records (Krow__Location__c) that can be assigned to resources and projects.

#### Who It's For

Administrators in organizations with multiple office locations or remote work designations.

#### Why Use It

Enables location-based resource filtering, reporting, and helps with office capacity planning.

#### How to Use It

1. Navigate to the Locations step in the wizard.
2. Click **New** to add a location.
3. Enter the location name and details.
4. Click **Save** to create the record.
5. Repeat for each office or work location.

#### Tips

- Use the CSV template to bulk import locations.
- Consider including a "Remote" location for distributed team members.

### 3.6 Rate Cards

#### What It Does

Configures bill rates by role and currency. Creates Krow__Krow_Rate_Card__c (the rate card) and Krow__Krow_Rate_Card_Role__c (individual role rates within each card).

#### Who It's For

Administrators and finance leads responsible for defining billing rates for different roles and project types.

#### Why Use It

Rate cards drive automatic bill rate calculation on projects, ensuring consistent and accurate client billing.

#### How to Use It

1. Navigate to the Rate Cards step in the wizard.
2. Click **New** to create a rate card.
3. Name the rate card and select the currency.
4. Add role-specific rates by selecting a project role and entering the bill rate.
5. Click **Save** to confirm the rate card.
6. Repeat to create additional rate cards for different currencies or client tiers.

#### Tips

- Ensure Project Roles are created before setting up rate cards, as rates are assigned per role.
- Rate cards can be maintained after onboarding via the Klient Config app.
- Use the CSV template for bulk rate card imports.

### 3.7 Time Off Types

#### What It Does

Defines time off categories such as vacation, sick leave, personal days, and other absence types. Creates Krow__Time_Off_Type__c records.

#### Who It's For

Administrators configuring the types of time off that resources can request and track.

#### Why Use It

Enables proper categorization and tracking of resource absences, which feeds into accurate capacity planning.

#### How to Use It

1. Navigate to the Time Off Types step in the wizard.
2. Click **New** to add a time off type.
3. Enter the type name (e.g., Vacation, Sick Leave, Personal).
4. Click **Save** to create the record.
5. Repeat for each time off category your organization tracks.

#### Tips

- Use the CSV template to bulk import time off types.
- Common starting types include Vacation, Sick Leave, and Personal Day.

### 3.8 Expense Types

#### What It Does

Creates expense categories (Krow__Expense_Type__c) used to classify and track project expenses such as travel, meals, software, and equipment.

#### Who It's For

Administrators and finance leads defining the expense categories available for project expense tracking.

#### Why Use It

Standardizes expense reporting across the organization and enables accurate expense categorization for billing and reporting.

#### How to Use It

1. Navigate to the Expense Types step in the wizard.
2. Click **New** to add an expense type.
3. Enter the expense type name (e.g., Travel, Meals, Software).
4. Click **Save** to create the record.
5. Repeat for each expense category.

#### Tips

- Align expense types with your organization's accounting categories for seamless financial reporting.

### 3.9 Skills & Certifications

#### What It Does

Builds a resource skills database by creating Krow__Resource_Skills__c records. Tracks technical skills, certifications, and competencies for each team member.

#### Who It's For

Administrators and resource managers building a skills inventory for better resource matching on projects.

#### Why Use It

Enables skill-based resource search and assignment, ensuring the right people are matched to the right projects.

#### How to Use It

1. Navigate to the Skills & Certifications step in the wizard.
2. Click **New** to add a skill or certification.
3. Enter the skill name and category.
4. Click **Save** to create the record.
5. Repeat for each skill or certification your organization tracks.

#### Tips

- Use the CSV template to bulk import skills if you have an existing skills database.
- Consider pairing skills with Proficiency Ratings for more granular resource matching.

### 3.10 Proficiency Ratings

#### What It Does

Defines skill proficiency scales (Krow__Proficiency_Rating__c) such as Beginner, Intermediate, Advanced, and Expert. These ratings are applied to resource skills.

#### Who It's For

Administrators and resource managers who want to measure and compare skill levels across the team.

#### Why Use It

Adds depth to your skills database by quantifying proficiency, enabling more precise resource matching for project requirements.

#### How to Use It

1. Navigate to the Proficiency Ratings step in the wizard.
2. Click **New** to add a proficiency level.
3. Enter the rating name (e.g., Beginner, Intermediate, Advanced, Expert).
4. Click **Save** to create the record.
5. Repeat for each proficiency level in your scale.

#### Tips

- A simple 4-level scale (Beginner, Intermediate, Advanced, Expert) works well for most organizations.
- Define proficiency ratings before assigning skills to resources so the ratings are available during skill assignment.

## Review & Completion

### 4.1 Configuration Review Page

#### What It Does

Displays colored tabs for all completed configuration steps. Click on a colored tab to revisit what you have already configured and continue where you left. Includes a "Continue" button to proceed.

#### Who It's For

Administrators who have completed some or all wizard steps and want to review their configuration before finalizing.

#### Why Use It

Provides a single summary view of all completed configuration, making it easy to spot gaps and revisit specific steps.

#### How to Use It

1. Reach the Configuration Review Page after completing the wizard steps.
2. Review the colored tabs representing each completed step.
3. Click on any colored tab to revisit and edit that step's configuration.
4. Click **Continue** when you are satisfied with your configuration.

#### Tips

- Colored tabs indicate completed steps; use them to quickly identify which areas need attention.
- You can return to this review page at any time before completing the wizard.

### 4.2 Ongoing Data Maintenance

#### What It Does

The wizard tabs (particularly Holidays, Project Roles, and Rate Cards) remain accessible after initial onboarding for ongoing data maintenance. Users can return anytime via the Klient Config app.

#### Who It's For

Administrators who need to update configuration data (holidays, roles, rates) on an ongoing basis after the initial setup.

#### Why Use It

Eliminates the need to manage configuration records directly in Salesforce setup; the wizard interface provides a simpler experience for routine updates.

#### How to Use It

1. Open the App Launcher and navigate to **Klient Config**.
2. Select **Onboarding Wizard**.
3. Click on the specific tab you want to update (e.g., Holidays, Project Roles, Rate Cards).
4. Make your changes and click **Save**.

#### Tips

- Commonly maintained items include annual holiday dates, new project roles, and updated rate cards.
- The wizard provides the same guided interface for maintenance as it does for initial setup.

### 4.3 Completion Screen

#### What It Does

Displays "Congrats! You have completed Klient Onboarding Wizard" with three action buttons: "Review Configuration", "Create your first Project", and "Follow our eLearning courses."

#### Who It's For

Administrators who have finished the onboarding wizard and are ready to start using Klient PSA.

#### Why Use It

Provides clear next steps after onboarding is complete, guiding users toward productive use of the system.

#### How to Use It

1. Complete all mandatory wizard steps and click through the review page.
2. On the completion screen, choose one of the three action buttons:

  - **Review Configuration** — returns to the configuration review page.
  - **Create your first Project** — navigates to project creation.
  - **Follow our eLearning courses** — opens the Klient eLearning portal.

#### Tips

- Creating your first project is a great way to validate that your configuration is correct.
- The eLearning courses cover advanced features beyond initial setup.

## Bulk Import

### 5.1 CSV to DataTable Import

#### What It Does

A built-in tool for uploading CSV files to populate configuration data in bulk. Works with the downloadable CSV templates available from the welcome screen.

#### Who It's For

Administrators who have large volumes of configuration data to import, such as roles, rate cards, locations, or skills.

#### Why Use It

Dramatically reduces setup time compared to manual entry, especially when migrating data from an existing system.

#### How to Use It

1. Download the CSV templates from the welcome screen (see 1.2 CSV Template Download).
2. Populate the template with your data, following the column format exactly.
3. Navigate to the relevant wizard step (e.g., Project Roles, Locations).
4. Use the CSV import option to upload your completed file.
5. Review the imported data in the wizard's data table.
6. Click **Save** to persist the imported records.

#### Tips

- Always use the provided CSV templates to ensure correct column formatting.
- Review imported data carefully before saving, as bulk imports are harder to undo than individual record edits.
- Supported import areas include: Organizations, Practices, Regions, Locations, Project Roles, Rate Cards, Skills, Time Off Types, and Work Schedules.

## Quick Reference Index

| # | Sub-Feature | Category | Primary Use Case |
| --- | --- | --- | --- |
| 1.1 | Welcome Screen & Get Started | Getting Started | Begin the onboarding process and review setup overview |
| 1.2 | CSV Template Download | Getting Started | Download templates for bulk data import |
| 1.3 | Progress Bar & Navigation | Getting Started | Track completion and navigate between wizard steps |
| 1.4 | Advisory Bar | Getting Started | Access contextual help, videos, and advisor contact |
| 2.1 | Organization Setup | Mandatory Configuration | Configure company entities and business units |
| 2.2 | Billing Types | Mandatory Configuration | Define project billing methods |
| 2.3 | Project Roles | Mandatory Configuration | Create role types for project assignments |
| 2.4 | Project Resources | Mandatory Configuration | Add team members and assign roles |
| 2.5 | Work Schedules | Mandatory Configuration | Define standard working hours and patterns |
| 3.1 | Holiday Schedules & Dates | Optional Configuration | Define corporate holidays and non-working days |
| 3.2 | Currency | Optional Configuration | Configure multi-currency support |
| 3.3 | Practices | Optional Configuration | Categorize work by business practice or department |
| 3.4 | Regions | Optional Configuration | Define geographic regions for reporting |
| 3.5 | Locations | Optional Configuration | Create office and work location records |
| 3.6 | Rate Cards | Optional Configuration | Set bill rates by role and currency |
| 3.7 | Time Off Types | Optional Configuration | Define vacation, sick leave, and other absence types |
| 3.8 | Expense Types | Optional Configuration | Create expense categories for project tracking |
| 3.9 | Skills & Certifications | Optional Configuration | Build a resource skills and certifications database |
| 3.10 | Proficiency Ratings | Optional Configuration | Define skill proficiency scales |
| 4.1 | Configuration Review Page | Review & Completion | Review all completed configuration steps |
| 4.2 | Ongoing Data Maintenance | Review & Completion | Update configuration data after initial onboarding |
| 4.3 | Completion Screen | Review & Completion | View next steps after completing the wizard |
| 5.1 | CSV to DataTable Import | Bulk Import | Upload CSV files to populate configuration data in bulk |
