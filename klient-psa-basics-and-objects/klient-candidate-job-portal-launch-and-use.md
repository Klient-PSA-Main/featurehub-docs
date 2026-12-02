---
title: "Klient Candidate Job Portal (Launch & Use)"
type: "Help Article"
feature: ""
category: ""
published: "2024-08-22"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzrmCAA"
keywords: ""
---

# Klient Candidate Job Portal (Launch & Use)

> Launch your Klient Candidate Job Portal website, so Candidates can apply to your Job Openings. This article helps you create a Candidate Job Portal and post Job Openings for recruitment, plus begin to manage Applications

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzrmCAA)*

---

# Table of Contents

### [Overview](#overview)
[Prerequisites](#Prerequisites)
[User Permission](#UserPermissions)
[How to Configure](#Configure)

#### [Navigating to the Candidate Job Portal](#Navigating)
[Creating a Candidate Job Portal site](#Creating)
[Give Candidates Permission to submit an application](#CandidatePermission)
[Update your visual branding](#visuals)

### [How to Use](#HowToUse)

#### [How to View Your Job Portal Site](#how_to_view)
[Posting a Job Opening](#PostingAJobOpening)
[How to see Applications and Job Candidates](#SeeApplicationsJobCandidates)
[Creating Job Orders from Resource Requests](#CreatingJobOrders)
[Closing a Job Posting](#CloseJobPosting)

---

# [Overview]

Set up your Klient Candidate Job Portal, so you can recruit candidates (image 1), post job listings (image 2) and create an applicant tracking system (image 3).

**Image 1**
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjWJ)
**Image 2**
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjWE)

**Image 3**
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjWO)

# [Prerequisites]

What you will see in screenshots below is based on the [Enhance Profile User Interface](https://help.salesforce.com/s/articleView?id=sf.users_profiles_about_enhanced_ui.htm&type=5). Please ensure you activate this Interface so you can follow along.

Creating a Candidate Job Portal will require a License Package Seat. Please [contact Klient support ](mailto:support@klient.com) to activate a free License Package Seat, compliments of Klient.

# [User Permissions]

To create a Candidate Job Portal, you will need System Administrator privileges. Permissions will be required to:

- Create and edit Sites on your Salesforce organization.
- Edit permissions on Guest Users.

# [How to Configure]

## [Navigating to the Candidate Job Portal]

1. Look at the top of any Salesforce page, click ![02e863126fef084a82dc1f96dea047ff.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjXl), then select Setup Home.
2. Enter the term 'sites' in the Quick Find box, to the top left of the page.
3. Under User Interface > Sites and Domains select ‘Sites’.
4. To create a new Candidate Job Portal, scroll down to the table at the bottom of the page. You will arrive at a table that lists your Sites.

  - If you already have a 'Careers' page, skip the section on Creating a Candidate Job Portal site. Begin on the section [Give Candidates permission to submit an application](#CandidatePermission).

## [Creating a Candidate Job Portal site]

1. In the header of that table that lists your sites, select ‘New’. You will arrive on a Site Edit page.

  - If you cannot see the ‘New’ button, request System Administrator privileges from your Salesforce Administrator.

2. On the Site Edit page for your Candidate Job Portal, fill in the fields with your company’s information and check the checkboxes as seen in the screenshot below.

  1. For Active Home Page: Choose Job_Detail or Job_Listing page
  2. Go to Default Web Address and add a tail to your site’s URL.
  3. Below Default Web Address, ensure Active is checked.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PojN)

## [Give Candidates permission to submit an application]

1. Go to the Site Detail and click Public Access Settings - This is where permissions are applied to the Guest User.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PiCS)

1. Navigate to Object Settings, which is the top highlight in green in the screenshot below.

- **Note**: Remember where to find Apex Class Access and Visualforce Page Access (also highlighted in green) because you will need to visit those pages once you’re done with Object Settings.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PiCr)

1. In **Object Settings**, you will need to check and modify 3 objects, Job Order, Applications and Candidate.

  1. **Job Order**. Ensure the ‘Read’ checkbox is checked under Object Permissions. Under Field Permissions, ensure all the Read Access boxes are checked.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002Pojh)

1. **Applications**.Ensure the ‘Read’ and ‘Create’ checkboxes are checked under Object Permissions. Under Field Permissions, ensure all the Read Access boxes are checked.
2. **Candidate**. Ensure the ‘Read’ and ‘Create’ checkboxes are checked under Object Permissions. Under Field Permissions, ensure all the Read Access boxes are checked.

1. In the **Apex Classes Access**, ensure access is given to the following classes. If not hit 'Edit', and ensure the following classes are in the Enabled column, as seen in the screenshot below:

  1. Krow.JobDetailController
  2. Krow.JobApplicationController
  3. Krow.JLExternalController

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PiY4)

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PiY9)

1. Travel to **Visualforce Page Access**. Ensure the following pages have access enabled. If not, hit 'Edit' and enable the following pages. Remember to hit save.

  1. Krow.Job_Listing
  2. Krow.Job_Detail
  3. Krow.Application

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002Pojr)

## [Update your visual branding]

1. In order to add/update the logo of the Job Opening site:

  1. Look at the top of any Salesforce page, click ![02e863126fef084a82dc1f96dea047ff.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjXR), then select Setup Home.
  2. Enter the term 'static resources' in the Quick Find box, to the top left of the page.
  3. In Static Resource, hit 'New' as in the screenshot below.

    1. Name your resource "Job_Detail_Page_Logo".
    2. Upload your logo File.
    3. Set your Cache Control as 'Public'.
    4. Hit 'Save'.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PiXf)

# [How to Use]

## [How to View Your Job Portal Site]

1. Look at the top of any Salesforce page, click ![02e863126fef084a82dc1f96dea047ff.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjXl), then select Setup Home.
2. Enter the term 'sites' in the Quick Find box, to the top left of the page.
3. Under User Interface > Sites and Domains select ‘Sites’.
4. Click the Site URL to visit your Job Portal site.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PokB)

## [Posting a Job Opening]

1. Open Job Orders in the App Launcher - the colored square blocks in the upper left of the Salesforce page.
2. On the Job Orders page, ensure you change your List View to ‘All’ to see all your Job Orders.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjSq)

1. In the top right, select ‘New’ to create a new Job Order. You can add the following fields:

  1. Proposed Job Title, Job Description details, and information including the Start Date and End Date of an assignment if applicable, Hours, Project Role, Location, and Region. To make a Job Order public, so it appears publicly as a Job Opening on your Candidate Job Portal, you need to:

    1. Check the box ‘Post Externally’
    2. Change the Status to Open.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjSr)

## [How to see Applications and Job Candidates]

1. Open Applications in the App Launcher.
2. On the Applications page, ensure you change your List View to ‘All’ to see all your Applications.
3. Select an Application to see details, including any associated Job Order and Resource Requests.
4. Find CVs or attached documents in the Related tab.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000BOQP&feoid=00N1P00000A2Spm&refid=0EM4z000002PjUh)

1. Once a candidate has applied, both an Application and Candidate record are created against that specific Job Order.

  - Tip: Use Chatter to contact the hiring managers and let them know about about promising Candidates.

## [Creating Job Orders from Resource Requests]

1. Open Resource Requests in the App Launcher.
2. Select a Resource Request. On the Resource Requests page, ensure you change your List View to ‘All’ to see all your Resource Requests.
3. Create a Job Order by pressing the ‘Create Job Order’ button. This will create a corresponding Job Order using the details from the Resource Request of a Project.

## [Closing a Job Posting]

1. Once a candidate is selected, the Status of the Job Order can be ‘Closed’, removing the posting from the Job Portal.
