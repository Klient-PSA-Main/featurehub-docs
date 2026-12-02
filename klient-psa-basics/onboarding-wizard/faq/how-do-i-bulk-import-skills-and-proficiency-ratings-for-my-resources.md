---
title: "How do I bulk import skills and proficiency ratings for my resources?"
type: "FAQ"
feature: "Onboarding Wizard"
category: "Klient PSA Basics"
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cGtN0AU"
keywords: "bulk import skills, import skills and certifications, proficiency rating import, resource skills import, onboarding wizard skills csv, project resource skill data loader, upload skills csv"
---

# How do I bulk import skills and proficiency ratings for my resources?

> Import your list of skills with the Onboarding Wizard, then give each resource their skills and ratings with Data Loader, because the wizard does not import resource skills.

*FAQ · [Onboarding Wizard](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cGtN0AU)*

---

## Question

How do I bulk import skills and proficiency ratings for my resources?

## Answer

Import your list of skills with the Onboarding Wizard, then give each resource their skills and ratings with Data Loader, because the wizard does not import resource skills.

1. **Skills:** open the Onboarding Wizard (App Launcher > **Klient Config** > **Onboarding Wizard**), go to the **Skills & Certifications** step and click **Upload CSV**. In the window that opens, click **Download CSV Template**, replace the sample row with your skill names in the **Name** column (the template's only column), upload the file saved as UTF-8, and click **Save**.
2. **Proficiency ratings:** in the **Proficiency Ratings** step, enter each rating's **Name** and **Rating** in the table, using **Create new** to add rows. There is no CSV upload for ratings. If none exist yet, the wizard suggests Interested (0%), Beginner (25%), Intermediate (50%), Advanced (75%) and Master (100%).
3. **Each resource's skills:** with Data Loader, insert **Project Resource Skill** (`Krow__Project_Resource_Skill__c`) records with three columns: **Project Resource** (`Krow__Project_Resource__c`, required), **Project Skill** (`Krow__Project_Skill__c`) and **Proficiency Rating** (`Krow__Proficiency_Rating__c`). Use record IDs, not names, and do not map **Name**: it is numbered automatically.

For example, a row with a resource's ID, the ID of the skill Salesforce Administrator and the ID of the rating Advanced gives that resource Salesforce Administrator at 75%.

- Load the skills and ratings first, because each resource skill points to them.
- The Project Resource on a resource skill cannot be changed after it is loaded; delete the row and load it again instead.
- The user running the load needs edit access to the Project Resource records.
- Duplicates are not blocked. If a resource has the same skill twice, the Resource Planner's **Skill(s)** filter uses the higher rating.
- To add a few skills by hand, use the **Project Resource Skills** related list on the Project Resource record.

Question: How do I bulk import skills and proficiency ratings for my resources? Answer:

Import your list of skills with the Onboarding Wizard, then give each resource their skills and ratings with Data Loader, because the wizard does not import resource skills.

1. **Skills:** open the Onboarding Wizard (App Launcher > **Klient Config** > **Onboarding Wizard**), go to the **Skills & Certifications** step and click **Upload CSV**. In the window that opens, click **Download CSV Template**, replace the sample row with your skill names in the **Name** column (the template's only column), upload the file saved as UTF-8, and click **Save**.
2. **Proficiency ratings:** in the **Proficiency Ratings** step, enter each rating's **Name** and **Rating** in the table, using **Create new** to add rows. There is no CSV upload for ratings. If none exist yet, the wizard suggests Interested (0%), Beginner (25%), Intermediate (50%), Advanced (75%) and Master (100%).
3. **Each resource's skills:** with Data Loader, insert **Project Resource Skill** (`Krow__Project_Resource_Skill__c`) records with three columns: **Project Resource** (`Krow__Project_Resource__c`, required), **Project Skill** (`Krow__Project_Skill__c`) and **Proficiency Rating** (`Krow__Proficiency_Rating__c`). Use record IDs, not names, and do not map **Name**: it is numbered automatically.

For example, a row with a resource's ID, the ID of the skill Salesforce Administrator and the ID of the rating Advanced gives that resource Salesforce Administrator at 75%.

- Load the skills and ratings first, because each resource skill points to them.
- The Project Resource on a resource skill cannot be changed after it is loaded; delete the row and load it again instead.
- The user running the load needs edit access to the Project Resource records.
- Duplicates are not blocked. If a resource has the same skill twice, the Resource Planner's **Skill(s)** filter uses the higher rating.
- To add a few skills by hand, use the **Project Resource Skills** related list on the Project Resource record.
