---
title: "Klient PSA for Sales - Admin Guide"
type: "Admin Guide"
feature: "Klient PSA for Sales"
category: "Estimates & Forecast"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBRN0A2"
keywords: "Klient PSA for Sales, professional services estimating software, services quoting in Salesforce, Salesforce services estimate, statement of work estimate, project margin before the deal closes, resource availability for presales, opportunity products from a project plan, PSA quote to project handoff"
---

# Klient PSA for Sales - Admin Guide

> Set up Klient PSA for Sales: permission set, Opportunity and proposal buttons, template sharing, work schedules, product templates and pipeline hours.

*Admin Guide · [Klient PSA for Sales](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBRN0A2)*

---

Admin Guide

# Klient PSA for Sales

Set up Service Estimates in Klient PSA for Sales so sellers can estimate, staff and price services deals in Salesforce, then generate a Klient Proposal or opportunity products.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Security and scope](#security)

---

## 1. Setup Steps

**You need:**

- Klient PSA installed in the org (all steps).
- Klient PSA for Sales installed in the same org (all steps).
- Opportunities and Products in use in Sales Cloud, with a standard price book (Steps 2, 3, 6, 7 and 8).

### Step 1 — Assign the permission sets (Salesforce admin)

▼

**Why:** Each user who opens Service Estimates needs one of two permission sets. Estimators build, staff and price estimates and see cost and margin. Account executives can be given a view-only estimate with the price and no cost.

**Where:** Salesforce, signed in as a **System Administrator**.

| Permission set | For | What they can do |
| --- | --- | --- |
| **Klient Service Estimates** (`kpsa009__Klient_Service_Estimates`) | Sellers, presales and delivery leads who build estimates | Create and edit estimates, staff them, see cost and margin, generate a Klient Proposal or opportunity products. |
| **Klient Service Estimates - Sales** (`kpsa009__Klient_Service_Estimates_Sales`) | Account executives who only look at estimates | Open estimates read only: phases, team, hours and price. No cost, no margin, no save and no generate. The editor shows **View only**. |

Give each user one of the two, not both.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box (top left), type **Permission Sets** and open it.
2. Click **Klient Service Estimates**.
3. Click **Manage Assignments**, then **Add Assignment**.
4. Select each user who builds estimates, click **Next**, then **Assign**.
5. Back in **Permission Sets**, open **Klient Service Estimates - Sales** and assign it the same way to the users who only view estimates.

**Check:** signed in as an estimator, open the **App Launcher** and search **Service Estimates**. The tab opens the **New estimate** screen. Signed in as a view-only user, an estimate opens with **View only** where estimators see **Saved**, and dashes in place of cost and margin.

### Step 2 — Add the Service Estimates button to Opportunity and Klient Proposal (Salesforce admin)

▼

**Why:** Sellers open a deal's estimates from the opportunity, and a proposal's estimate from the proposal.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**. Click the **Object Manager** tab.
2. Open **Opportunity**, then click **Page Layouts** in the left menu.
3. Open the layout your sellers use.
4. In the palette at the top, click **Mobile & Lightning Actions**.
5. Drag **Service Estimates** into the **Salesforce Mobile and Lightning Experience Actions** section. If the section shows a message about predefined actions, click **override the predefined actions** first.
6. Click **Save**.
7. Back in **Object Manager**, open **Proposal** (`Krow__Proposal__c`), the Klient Proposal object.
8. Repeat the same steps on its page layout and click **Save**.

If your Opportunity or Klient Proposal record page uses Dynamic Actions, add **Service Estimates** to the highlights panel in the Lightning App Builder instead.

**Check:** open any opportunity. **Service Estimates** shows in the header buttons and opens the list of that opportunity's estimates.

![Opportunity record header in Salesforce with the Service Estimates button among the action buttons](https://klient.com/wp-content/uploads/2026/11/service-estimates-q1-opportunity-button-scaled.png)

*Service Estimates on the opportunity*

### Step 3 — Add the Klient Estimates related list to Opportunity (Salesforce admin)

▼

**Why:** Shows every estimate built for the deal directly on the opportunity record.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**. Click the **Object Manager** tab.
2. Open **Opportunity**, then click **Page Layouts**.
3. Open the layout your sellers use.
4. In the palette, click **Related Lists**.
5. Drag **Klient Estimates** into the related lists area.
6. Click **Save**.

The list comes from the **Opportunity** (`Krow__Project__c.kpsa009__Klient_Opportunity__c`) lookup on the Klient project behind each estimate.

**Check:** open an opportunity that has an estimate. The **Klient Estimates** related list shows it.

### Step 4 — Share Klient templates with sellers (Salesforce admin)

▼

**Why:** Sellers start estimates from Klient templates and build them from opportunity products; both need read access.

**Where:** Salesforce, signed in as a **System Administrator**.

If the organization-wide default for **Klient Project** is already Public Read Only or Public Read/Write, skip this step.

1. Click the **gear icon** (top right) → **Setup**. In **Quick Find**, type **Sharing Settings** and open it.
2. Scroll to **Klient Project Sharing Rules** and click **New**.
3. **Label**: `Klient templates for sellers`
4. **Rule Type**: **Based on criteria**.
5. Criteria row 1: **Project Template** (`Krow__Project_Template__c`) equals `True`.
6. Criteria row 2: **Task Template** (`Krow__Task_Template__c`) equals `True`.
7. Click **Add Filter Logic** and enter `1 OR 2`.
8. **Share with**: the public group or role that holds your sellers (for example **All Internal Users**).
9. **Access Level**: **Read Only**.
10. Click **Save**.

**Check:** signed in as a seller, open **Service Estimates** → **New estimate** → **Klient templates**. Your templates show as cards.

### Step 5 — Give template placeholders a work schedule (Klient admin)

▼

**Why:** Klient refuses to copy a template's people when one of them has no work schedule.

**Where:** Klient PSA in Salesforce, signed in as a **System Administrator** or Klient admin.

1. Open the **App Launcher**, search **Project Resources** and open it.
2. Open a placeholder used in your templates (**Placeholder** is checked on its record).
3. In the **Work Schedules** related list, click **New**.
4. Enter the hours per day in **Mon** to **Sun** (for example `8` Monday to Friday).
5. Click **Save**.
6. Repeat for every placeholder and named person assigned in a template.

**Check:** start a new estimate from a template that uses those placeholders. The team and task assignments copy with it.

### Step 6 — Link products to Klient templates (Salesforce admin)

▼

**Why:** Sellers build estimates from opportunity products; each product's template becomes an estimate or a phase.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**. Click the **Object Manager** tab.
2. Open **Product**, then click **Page Layouts** and open your product layout.
3. Drag the **Klient Template** (`Product2.kpsa009__Klient_Project_Template__c`) field onto the layout.
4. Click **Save**.
5. Open the **App Launcher**, search **Products** and open a services product.
6. Click **Edit**. In **Klient Template**, select the Klient project template or task template that delivers it.
7. Click **Save**. Repeat for each services product.
8. Optional: in **Object Manager** → **Opportunity** → **Page Layouts**, add **Klient Billing Type** (`Opportunity.kpsa009__Klient_Billing_Type__c`) and **Klient Rate Card** (`Opportunity.kpsa009__Klient_Rate_Card__c`), then click **Save**.

A project template becomes the estimate; a task template is added as a phase. A new estimate takes its rate card and billing type from the opportunity's **Klient Rate Card** and **Klient Billing Type** first, then from its template.

**Check:** add a linked product to an opportunity, then click **Service Estimates**. The product line is offered to build an estimate.

### Step 7 — Set the products for generated lines (Klient admin)

▼

**Why:** Every opportunity product or proposal line generated from an estimate needs a catalog product. Service Estimates takes it from Klient PSA's own setup, never from code.

**Where:** Klient PSA in Salesforce, signed in as a **System Administrator** or Klient admin.

1. Open the **App Launcher**, search **Billing Types** and open it.
2. Open a Billing Type whose **Billing Method** is **Time & Expense** (or Time & Materials). In **Default Product**, select the product you sell time and materials services as, for example Professional Services. Click **Save**.
3. Open a Billing Type whose **Billing Method** is **Fixed Fee**. In **Default Product**, select your fixed fee services product. Click **Save**.
4. Optional, Klient PSA 51.17 and later: open the **App Launcher**, search **Project Roles**, open a role and set its **Product** to sell that role's time as its own product (for example a Solution Architect product).

**How the product is chosen:**

- **Time and materials lines:** the role's **Product** when it has one. Otherwise the Default Product of the estimate's own Billing Type, when its method is Time & Expense. Otherwise the first Billing Type with that method.
- **Fixed fee lines:** the Default Product of the estimate's Billing Type when its method is Fixed Fee, otherwise the first Fixed Fee Billing Type.
- **Materials lines:** the product of their Project Billing Line.

**Check:** in an estimate, click **Generate** → **Opportunity products**. Every line shows a product. A line without one stops the generate and names the product to set up.

### Step 8 — Show the Klient fields on opportunity products (Salesforce admin)

▼

**Why:** Each generated opportunity product records the estimate and the phase it came from. A managed package can't change your layouts, so you add these fields yourself.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**. Click the **Object Manager** tab.
2. Open **Opportunity Product**, then click **Page Layouts** and open **Opportunity Product Layout**.
3. Drag a new **Section** below Product Information and name it `Klient PSA`.
4. Drag into it **Klient Project** (`kpsa009__Klient_Project__c`), **Klient Phase / Task** (`kpsa009__Klient_Task__c`) and **Klient Template** (`kpsa009__Klient_Project_Template__c`). Make each **Read-Only** from its wrench icon.
5. Click **Save**.
6. In **Object Manager**, open **Opportunity** → **Page Layouts** and open the layout your sellers use.
7. In the **Products** related list, click the wrench icon and add **Klient Project** and **Klient Phase / Task** to the columns. Click **OK**, then **Save**. Repeat for every Opportunity layout your sellers use.

**Check:** open an opportunity with products generated from an estimate. The **Products** list shows each line's Klient project and phase.

### Step 9 — Price in days (Klient admin, optional)

▼

**Why:** Firms that sell day rates see effort in days and prices per day in the estimate, while Klient PSA keeps planning and delivery in hours.

**Where:** Klient PSA in Salesforce, signed in as a **System Administrator** or Klient admin.

1. Click the **gear icon** (top right) → **Setup** → **Object Manager**. Open **Project Rate Card** and add **Pricing Unit** and **Hours per Day** to its page layout. Open **Project Rate Card Role** and add **Daily Rate**. Click **Save** on each.
2. Open the **App Launcher**, search **Project Rate Cards** and open the rate card to price in days.
3. Set **Pricing Unit** to **Day** and **Hours per Day** to your billable day (for example `7`). Click **Save**.
4. On each of its roles, set **Daily Rate** (for example `800`). Click **Save**.

The estimate shows effort in days and rates per day. Klient PSA stores the hours (days × Hours per Day) and the hourly rate behind each daily rate, so availability, time and delivery are unchanged. Generated lines are days at the daily rate.

**Check:** open an estimate that uses this rate card. Its plan shows days and the team shows daily rates.

### Step 10 — Map the pipeline status for Resource Utilization (Klient admin)

▼

**Why:** Resource Utilization shows the pipeline hours of open estimates only when a Project Assignment status is mapped as pipeline.

**Where:** Klient PSA in Salesforce, signed in as a **System Administrator** or Klient admin.

1. Open the **App Launcher**, search **Color Mapping** and open it.
2. Scroll to the **Resource Utilization Fields Status** section.
3. In the **Pipeline Hours** row, select **Pipeline**.
4. Click **Save** in that section.

**Check:** after the next Resource Utilization update, a person staffed on a Pipeline estimate shows pipeline hours for those weeks.

### Step 11 — Set up regions and AI agents for team simulation (Klient admin, optional)

▼

**Why:Swap all by Region** in Simulate team only moves team members whose Project Resource has a region, to a resource with the same role in the target region. AI agents appear in their own **Agents** section of the People tab.

**Where:** Klient PSA in Salesforce, on the **Project Resource** records.

1. On each placeholder sellers staff with, set **Region** (for example North America).
2. For each region you sell from, such as Offshore, create a placeholder per role with its **Region** and **Cost Rate**.
3. For each AI agent, tick **AI Agent** on its Project Resource and set its **Cost Rate**.

**Check:** in an estimate, **Simulate team** → **Swap all by Region** lists your regions, and swapping moves every placeholder that has a counterpart.

### Step 12 — Turn on Scopey, the AI planning assistant (Salesforce admin, optional)

▼

**Why:** Scopey builds and edits estimates from a description or a call transcript. Its tab appears only when the Scopey add-on is in the org.

**Where:** Salesforce Setup, signed in as a **System Administrator**.

1. Ask your Klient Customer Success Manager to install the Scopey add-on in your org.
2. In Setup, open **Einstein Setup** and make sure Einstein generative AI is turned on.

**Check:** open an estimate: the left panel shows a **Scopey** tab. Send "Which phase has the lowest margin?" and Scopey answers.

**Data:** Scopey sends the plan on screen, up to 40 people names and the roles' cost rates to the model through the Einstein Trust Layer, with no external key.

## 2. Troubleshooting

| Symptom | Fix |
| --- | --- |
| The Scopey tab is missing from the editor. | The Scopey add-on isn't installed in the org. See Step 12. |
| Swap all by Region in Simulate team moves nobody, or only some roles. | The team's placeholders have no region, or the target region has no resource with that role. See Step 11. |
| Starting from a template fails with "Klient can't copy the people of this template: … has no work schedule." | Give each named placeholder or person a work schedule (Step 5), then try again. |
| A seller can't build an estimate from the opportunity's products, or sees no Klient templates. | Share the Klient templates with sellers (Step 4) and check each product's **Klient Template** (Step 6). |
| Pipeline hours are blank in Resource Utilization. | Map **Pipeline** in **Pipeline Hours** (Step 10). |
| "Klient is still busy with this estimate" shows on save. | Wait. Klient is still copying the template in the background, and the save retries on its own. |
| Generate stops with "No product for … set a Default Product on a Billing Type whose Billing Method is …". | Set the Default Product on a Billing Type with that method, or a Product on the role (Step 7). |
| An account executive can't save or generate, and sees dashes for cost and margin. | Expected with **Klient Service Estimates - Sales**, which is view only. Give users who build estimates **Klient Service Estimates** instead (Step 1). |
| No **Service Estimates** button on the opportunity or proposal. | Add it to the page layout or, with Dynamic Actions, to the record page (Step 2), and check the permission set (Step 1). |

## 3. Security and scope

- **Record access.** Sellers see only the opportunities and estimates their Salesforce sharing gives them access to.
- **Shared Klient records.** Skills edited from an estimate save at once to the shared Klient records, not only to the estimate.
- **Pipeline only.** People on a Pipeline estimate count in forecasting and availability; nobody is booked until the project leaves Pipeline.
- **Cost visibility.** Users with **Klient Service Estimates - Sales** never receive cost rates, cost or margin from the server; the screen shows dashes.
- **Revoking access.** Remove the **Klient Service Estimates** or **Klient Service Estimates - Sales** permission set assignment (Step 1).
