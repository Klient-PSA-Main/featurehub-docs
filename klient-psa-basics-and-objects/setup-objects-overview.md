---
title: "Setup Objects Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJMsCAO"
keywords: "what objects to configure first, initial setup records, list of klient custom objects, setup order of objects, mandatory setup objects, configure holiday schedule organization practices, onboarding wizard objects, required data before starting, regions locations setup"
---

# Setup Objects Overview

> Are you working on the initial configration of your Klient account? Read this brief description of the custom Klient objects that can help you set up your organization.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJMsCAO)*

---

##### Table Of Contents

- [Description](#HaZACAHtEqI)
- [List of Setup Objects](#HaZACAxCVAX)
- [Related Articles](#HaZACAicNA9)

---

# Setup Objects Overview

Creating your Setup Objects is a key step in the initial configuration of your Klient account. This article introduces the different setup objects and their role on the Klient platform.

---

# Description

Klient uses a wide array of custom objects to help you run your business smoothly. Some are created as you use the platform, manage your projects, generate invoices, and so on. But other objects need to be created from the get-go, to make sure you start your Klient journey on the right foot. These are what we call **Setup Objects**.

There are 17 different Setup Objects in Klient. While some of them are optional, we encourage you to go through the entire list below to understand the role of each object and how they can benefit your organization.

It is also recommended to create the objects **in the order they are presented below**. Objects further down the list may be dependent on other objects, and adding them in the right order could avoid you a lot of back-and-forth.

If you are not sure where to start, our [Onboarding Wizard](https://krowsoftware.my.site.com/customer/s/article/Onboarding-Wizard) is a convenient, step-by-step tool that can help you in this process. Try it out now!

---

# List of Setup Objects

Click on each object in the list below to find out more about it.

## [Holiday Schedules](https://krowsoftware.my.site.com/customer/s/article/Holiday-Schedule-Object)

**Required:** No

**Included in Onboarding Wizard:** Yes

The Holiday Schedule object groups the corporate holidays that are recognized by your company. Since different regions observe different holidays, you can create multiple Holiday Schedules, each with its own set of Holiday Dates, for the various locations where you operate.

## [Holiday Dates](https://krowsoftware.my.site.com/customer/s/article/Holiday-Dates)

**Required:** No

**Included in Onboarding Wizard:** No

The Holiday Dates object helps you define the specific dates observed as holidays in your organization.

## [Organization](https://krowsoftware.my.site.com/customer/s/article/Klient-Setup-Object-Organization)

**Required:** Yes

**Included in Onboarding Wizard:** Yes

Organizations represent any company you deliver and bill from. This usually stands for your Company but could also represent multiple business entities under your Company that have different billing requirements.

## [Practices](https://krowsoftware.my.site.com/customer/s/article/Practices-Object)

**Required:** No

**Included in Onboarding Wizard:** Yes

The Practices object is where you can list out your practices or work streams, for reporting and filtering purposes.

## [Regions](https://krowsoftware.my.site.com/customer/s/article/Region)

**Required:** No

**Included in Onboarding Wizard:** Yes

The Region object lets you identify the geographic regions where you operate, for reporting and filtering purposes.

## [Locations](https://krowsoftware.my.site.com/customer/s/article/Location)

**Required:** No

**Included in Onboarding Wizard:** Yes

The Location object allows you to list out specific work locations for reporting and filtering purposes.

## [Project Roles](https://krowsoftware.my.site.com/customer/s/article/Project-Roles-Object)

**Required:** Yes

**Included in Onboarding Wizard:** Yes

The Project Roles object represents the different roles a Project Resource can have within a project.

## [Project Rate Cards](https://krowsoftware.my.site.com/customer/s/article/Project-Rate-Card-Object)

**Required:** Yes

**Included in Onboarding Wizard:** Yes

The Project Rate Card object is used to define default Bill Rates per Role, for Klient Projects. In combination with the Project Rate Card Role object, it sets the Bill Rate to apply when a Project Assignment is first assigned to a Klient Project, based on the Project Resource’s Role in that Klient Project.

## [Project Rate Card Roles](https://krowsoftware.my.site.com/customer/s/article/Project-Rate-Card-Role-Object)

**Required:** Yes

**Included in Onboarding Wizard:** No

The Project Rate Card Role object defines the default Bill rate of a Role within a Project Rate Card.

## [Project Resources](https://krowsoftware.my.site.com/customer/s/article/Project-Resources-Object)

**Required:** Yes

**Included in Onboarding Wizard:** Yes

The Project Resources object represents all people that are involved in the delivery of services through projects. Anyone who manages projects, is scheduled on tasks or fills a timesheet, whether as an employee or a subcontractor, must exist as a Project Resource.

## [Work Schedules](https://krowsoftware.my.site.com/customer/s/article/Work-Schedule-Object)

**Required:** Yes

**Included in Onboarding Wizard:** Yes

The Work Schedule object represents the standard hours a resource works each day of a given week, as well as the Holiday Schedule related to that resource.

## [Time Off Types](https://krowsoftware.my.site.com/customer/s/article/Time-Off-Types)

**Required:** Yes

**Included in Onboarding Wizard:** Yes

The Time Off Type object allows you to list the different types of time off your organization offers, and to specify which of your My Time Off Types should be considered in Utilization calculations and reporting. The Time Off Type object corresponds to the Type field of My Time Off.

## [Expense Types](https://krowsoftware.my.site.com/customer/s/article/Expense-Types-Object)

**Required:** No

**Included in Onboarding Wizard:** Yes

The Expense Type object is used to define the various types of expenses that your organization tracks.

## [Expense Rates](https://krowsoftware.my.site.com/customer/s/article/Expense-Rates-Object)

**Required:** No

**Included in Onboarding Wizard:** No

The Expense Rate object is used to define the rates with which the system calculates the amount of expenses where the selected Expense Type is Mileage/Fuel.

## [Billing Types](https://krowsoftware.my.site.com/customer/s/article/Billing-Type-Object)

**Required:** Yes

**Included in Onboarding Wizard:** Yes

The Billing Type object is used to define the different ways you charge for the services offered by your organization. Klient has a defined set of billing methods and the Billing Type records let you set the parameters of the Billing methods you want to use, including naming Billing Types in a way that makes sense for the users. You control which items are to be considered when running Generate Invoice by setting a Billing type on each project.

## [Skills & Certifications](https://krowsoftware.my.site.com/customer/s/article/Skill-Certifications-Object)

**Required:** No

**Included in Onboarding Wizard:** Yes

The Skill & Certification object is where you can identify the skills and certifications you want to track for your business.

## [Proficiency Ratings](https://krowsoftware.my.site.com/customer/s/article/Proficiency-Ratings-Object)

**Required:** No

**Included in Onboarding Wizard:** Yes

The Proficiency Ratings object is a child of the Skill & Certifications object that allows your to establish a rating system for your resources’ skills.

---

# Related Articles

[Set Up Klient with the Onboarding Wizard](https://krowsoftware.my.site.com/customer/s/article/Onboarding-Wizard)
