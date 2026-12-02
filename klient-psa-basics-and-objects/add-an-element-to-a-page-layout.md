---
title: "Add an Element to a Page Layout"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJ03CAG"
keywords: "add a field to a record page, missing field after upgrade, put a button on a layout, edit page layout, field not showing on record, add column to object page, customize record layout, page layout not updated after upgrade, drag field onto layout, show hidden field, add new klient field, object manager page layout"
---

# Add an Element to a Page Layout

> Find out how to add a field or other element to the page layout of a Klient custom object after a software upgrade.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJ03CAG)*

---

##### Table Of Contents

- [Overview](#YPKACAKyMhk)
- [Prerequisites](#YPKACA8GH21)

  - [Required Version](#YPKACA30p1O)
  - [User Permissions](#YPKACA3IvBS)

- [How to Configure](#YPKACATyC8M)

  - [Navigating to the Page Layout](#YPKACAO6yLg)
  - [Updating the Page Layout](#YPKACADGlrH)
  - [Editing Field Properties](#EditingFieldProperties)

- [Related Articles](#YPKACA61rwA)

---

# Add a Field to a Page Layout

# Overview

In Salesforce, the specific fields and elements displayed on an object page and their position are defined through **page layouts**. When you initially install Klient, each custom object’s page layout is specially designed to display the fields and features you need the most, and you can customize them for your environment.

## Why Do I Need to Edit a Page Layout?

Page layouts are not upgradeable. In other words, they do not get automatically updated when you upgrade to a newer Klient version.

From time to time, Klient adds new fields or buttons to existing objects, changes the properties of fields, or moves things around on page layouts. Since these changes are not applied by the system in the context of an upgrade, you need to make the changes manually if you want them to be visible to your users.

Whenever you upgrade to a newer Klient version, make sure to read the [Release Notes](http://add new fields to existing objects, change the properties of fields on page layouts, add new buttons or move things around page layouts); this is where we indicate any required updates to Klient object page layouts.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To update an object’s page layout, the user needs a **System Administrator** user profile.

# How to Configure

In order to update a page layout, you will need the following information:

- The **object** whose page layout will be updated
- The type and name of the **element(s)** that must be added to the page layout
- The **desired location** of the field within the layout

## Navigating to the Page Layout

1. Click the **cog icon** in the top right corner to open the Setup interface.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIS&feoid=00N1P00000A2Spm&refid=0EM4z0000047mbN)

1. In the **Object Manager** tab, go to the search bar and enter the name of the object you wish to edit.
2. Click the desired object in the search results.

![image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIS&feoid=00N1P00000A2Spm&refid=0EM4z0000047mbS)

1. In the left sidebar, select the **Page Layouts** section.
2. Select the relevant page layout in the list.

![image (2).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIS&feoid=00N1P00000A2Spm&refid=0EM4z0000047mbX)

​

## Updating the Page Layout

1. In the top section, select the appropriate **element type** in the left side picklist and locate the desired element (all elements are listed in alphabetical order).

![image (3).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIS&feoid=00N1P00000A2Spm&refid=0EM4z0000047mbc)

1. Click and drag the element down to the desired section.

> **Note: **For field type elements, the **lock icon** next to a field indicates that the field is read only.

![Step 7 image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIS&feoid=00N1P00000A2Spm&refid=0EM4z0000047mdx)

1. Click the **Save** button in the top section to confirm the changes.

## []Editing Field Properties

You can edit two properties of fields on record page layouts: **Read-Only** and **Required**.

When you edit a record from its record page, **Read-Only** fields cannot be modified. On the other hand, **Required** fields are indicated with a red asterisk and they must be populated in order to save changes:
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIS&feoid=00N1P00000A2Spm&refid=0EMN300000418fc)

> **Note:** System administrators and other users with specific system permissions may be able to edit Read-Only fields.

You can mark a field as **Read-Only** or **Required** within a page layout:

1. Go to **Setup > Object Manager** and select the desired object.
2. Click **Page Layouts** in the left sidebar, then select the relevant page layout.
3. Hover over the desired field and click the **wrench icon**.
4. In the **Field Properties popup**, check the **Required** or **Read-Only** box and click **OK**.
5. Scroll back to the top section of the page and click **Save**.

![Image](https://krowsoftware.file.force.com/sfc/dist/version/renditionDownload?rendition=ORIGINAL_Gif&versionId=068N3000006PcYH&operationContext=DELIVERY&contentId=05TN3000008C6wU&page=0&d=/a/N30000005xaX/jAkJAaf0xQ0T.J76TS3WtcpbxoAStLgnoMpUDTEh0Mg&oid=00D1a000000ZDhf&dpt=null&viewId=)

It is worth noting that editing a field’s properties on a page layout does not affect the object’s overall properties, meaning that the fields may not be **Read-Only** or **Required** on other interfaces.

# Related Articles

[Salesforce Help - Page Layouts](https://help.salesforce.com/s/articleView?id=sf.customize_layout.htm&type=5)
[Update the Picklist Values of a Field](https://krowsoftware.my.site.com/customer/s/article/Update-the-Picklist-Values-of-a-Field)
[Update the Help Text of a Field](https://krowsoftware.my.site.com/customer/s/article/Update-the-Help-Text-of-a-Field)
