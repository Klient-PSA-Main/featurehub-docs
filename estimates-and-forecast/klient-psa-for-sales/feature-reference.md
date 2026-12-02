---
title: "Klient PSA for Sales - Feature Reference"
type: "Feature Reference"
feature: "Klient PSA for Sales"
category: "Estimates & Forecast"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBSz0AM"
keywords: "Klient PSA for Sales, professional services estimating software, services quoting in Salesforce, Salesforce services estimate, statement of work estimate, project margin before the deal closes, resource availability for presales, opportunity products from a project plan, PSA quote to project handoff"
---

# Klient PSA for Sales - Feature Reference

> Every Service Estimates capability in Klient PSA for Sales: start, plan, staff and price a services estimate, then generate a Klient Proposal or opportunity products.

*Feature Reference · [Klient PSA for Sales](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBSz0AM)*

---

Feature Reference

# Klient PSA for Sales

Service Estimates in Klient PSA for Sales lets a seller estimate a services deal in Salesforce as a Klient project in Pipeline, staff it, check margin and availability, then generate the commercial record behind the SOW: a Klient Proposal with a draft SOW, or opportunity products.

Start an estimate

[1.1 Service Estimates tab and buttons](#feature-1-1) [1.2 Estimates of an opportunity](#feature-1-2) [1.3 New estimate start screen](#feature-1-3) [1.4 Estimates built from opportunity products](#feature-1-4)

Plan the work

[2.1 Editor and layouts](#feature-2-1) [2.2 Phases, tasks, milestones and dependencies](#feature-2-2) [2.3 Task templates](#feature-2-3) [2.4 Materials](#feature-2-4) [2.5 Open several estimates together](#feature-2-5) [2.6 Plan with Scopey](#feature-2-6)

Staff the estimate

[3.1 Roles, placeholders and people](#feature-3-1) [3.2 Workload and availability](#feature-3-2) [3.3 Scheduling patterns](#feature-3-3) [3.4 Skills fit](#feature-3-4) [3.5 Simulate team](#feature-3-5) [3.6 Human vs agent effort](#feature-3-6)

Price and margin

[4.1 Billing type per estimate](#feature-4-1) [4.2 Margin and issues ribbon, Details](#feature-4-2)

Generate the commercial record

[5.1 Generate panel](#feature-5-1) [5.2 Klient Proposal with draft SOW](#feature-5-2) [5.3 Opportunity products](#feature-5-3)

---

## 1. Start an estimate

### 1.1 Service Estimates tab and buttons

Open Service Estimates from the App Launcher, from an opportunity, or from a Klient Proposal.

#### What it does

The **Service Estimates** tab opens the app. The **Service Estimates** button on an opportunity opens the list of that opportunity's estimates. The same button on a Klient Proposal opens the estimate the proposal came from.

#### Who it's for

Sellers, presales consultants and solution architects who scope services deals in Salesforce.

#### Why use it

The estimate is always one click from the deal and from the commercial record it generated.

![Service Estimates button in the header of a Salesforce opportunity record](https://klient.com/wp-content/uploads/2026/11/service-estimates-q1-opportunity-button-scaled.png)

Service Estimates on the opportunity

#### How to Use It

1. From the App Launcher, open the **Service Estimates** tab.
2. Or, on an opportunity, click **Service Estimates** to see the estimates built for it.
3. Or, on a Klient Proposal, click **Service Estimates** to open its estimate.

Wherever you open it from, an estimate opens full screen with the side panels closed, so the plan has the whole window. A blank estimate opens on **Scopey** instead (see [2.6](#feature-2-6)).

#### Tips

- If you do not see the button, ask your admin to add it to the page layout.

### 1.2 Estimates of an opportunity

See every estimate built for a deal, start a new one, or open several together.

#### What it does

The list says how many estimates were built for the opportunity ("N estimates were built for this opportunity"). Badges show where each estimate comes from: **This opportunity** or **Same account**.

#### Who it's for

Sellers working a deal with several projects, options or phases.

#### Why use it

One opportunity can carry many estimates. You see them all in one place and compare them before you commit.

![List of the estimates built for an opportunity with This opportunity and Same account badges](https://klient.com/wp-content/uploads/2026/11/service-estimates-s4-opportunity-estimates-scaled.png)

Every estimate built for the deal

#### How to Use It

1. On the opportunity, click **Service Estimates**.
2. Click an estimate to open it, or click **New estimate** to start one.
3. To review several at once, select them (or click **Select all**), then click **Open N together**.

#### Tips

- **Same account** marks estimates built for the same customer.
- See [2.5 Open several estimates together](#feature-2-5).

### 1.3 New estimate start screen

Start an estimate in three steps: **1 Start from**, **2 Project questions**, **3 Plan, staff & price**.

#### What it does

Lets you start from a recent estimate, a Klient template, a copy of a past project, an existing estimate, or a blank plan. Then you answer a few questions about the engagement and the commercial terms.

#### Who it's for

Sellers and presales teams who reuse proven delivery plans.

#### Why use it

Templates show their margin against target before you pick one, so you start from a plan that is known to be profitable.

![New estimate start screen with Klient template cards showing tasks, hours, dates and margin against target](https://klient.com/wp-content/uploads/2026/11/service-estimates-f1-start-screen-scaled.png)

Start from a template that shows its margin

#### How to Use It

1. Click **New estimate**.
2. In **Start from**, pick a tab:

  - **Recent**: your recent estimates.
  - **Klient templates**: each card shows tasks, hours, dates and **Margin X% · target Y%**.
  - **Copy a past project**: copies the tasks and links, then the team, then the task assignments. The button shows the progress.
  - **Open an estimate**: open an existing estimate.
  - **Blank**: start with an empty plan.

3. In **Project questions**, describe the engagement and the commercial terms. If the deal has no opportunity yet, create one inline with **New opportunity**.
4. Continue to **Plan, staff & price** to open the editor.

#### Tips

- A new estimate takes its rate card and billing type from the opportunity first (**Klient Billing Type** and **Klient Rate Card**), then from the template.

### 1.4 Estimates built from opportunity products

Turn the products on an opportunity into estimates when those products are linked to a Klient template.

#### What it does

For each opportunity product whose product has a Klient Template, Klient PSA for Sales builds an estimate from that template. You choose one estimate per line, or group lines into projects.

#### Who it's for

Sellers who build the deal from a product catalog first, then scope the services.

#### Why use it

The products already on the deal become delivery plans without retyping the scope.

#### How to Use It

1. Add products to the opportunity. Products linked to a Klient template can become estimates.
2. Choose one estimate per line, or group lines into projects.
3. Open the estimate. While the template is still being copied, the ribbon says **adding the template…**.

#### Tips

- The template copies in the background; the plan fills in when the copy ends.
- Products are linked to Klient templates by your admin.

## 2. Plan the work

### 2.1 Editor and layouts

Plan, staff and price the estimate in one screen.

#### What it does

The header shows the account, the **Pipeline** status, the dates, the number of weeks and the opportunity. The left panel holds **People**, **Templates**, **Materials** and, when the Scopey add-on is installed, **Scopey**. The plan shows phases and tasks, with the workload underneath.

#### Who it's for

Sellers and presales consultants building the delivery plan behind a quote or SOW.

#### Why use it

Scope, team, availability and margin change together, so every edit shows its effect on price and profit right away.

![Estimate editor with the plan, the workload grid and the margin ribbon for a field service rollout](https://klient.com/wp-content/uploads/2026/11/service-estimates-s1-estimate-editor-scaled.png)

The estimate editor: plan, workload and margin in one screen

#### How to Use It

1. Pick a layout: **Grid**, **Gantt**, **Timeline** or **Assignments**.
2. On the timeline, pick the unit (**Hours**, **Days**, **Weeks**, **Months**, **Quarters**, **Years**) and zoom in or out.
3. Use **Undo** and **Redo** to step through your changes.
4. Click **Save** to store your changes; the indicator then reads **Saved**. There is no timed autosave: until you save, **Undo** can take any change back. Scopey's changes, adding a template, Generate and Simulate team save first. Leaving with unsaved changes asks before closing.
5. Click the full screen button to give the plan the whole window.

#### Header buttons

| Button | What it does |
| --- | --- |
| **Simulate team** | Try another team without changing the estimate. See [3.5](#feature-3-5). |
| **Undo** / **Redo** | Step back or forward through your edits. |
| **Generate** | Create the commercial record. See [5.1](#feature-5-1). |
| **Saved** | Shows that your changes are saved. |
| Full screen | Expands the editor. |

### 2.2 Phases, tasks, milestones and dependencies

Structure the work into phases and tasks, add payment milestones, and link tasks.

#### What it does

Phases group tasks. Milestones carry a payment amount. Dependencies link tasks as Finish-to-Start (FS), Start-to-Start (SS), Finish-to-Finish (FF) or Start-to-Finish (SF), with lag.

#### Who it's for

Presales consultants and project managers shaping the delivery plan.

#### Why use it

The estimate becomes the real project plan: the same phases, tasks and milestones carry into delivery.

![Estimate plan showing phases, tasks, payment milestones and dependency links on the Gantt](https://klient.com/wp-content/uploads/2026/11/service-estimates-f2-plan-phases-milestones-scaled.png)

Phases, tasks, payment milestones and links

#### How to Use It

1. Add a phase, then add tasks under it.
2. Add a milestone and enter its payment amount.
3. Link two tasks and pick the dependency type (FS, SS, FF or SF). Add lag if needed.
4. Open a task to set its details in the task window:

  - Working days and hours
  - Split
  - Skip time off
  - Checklist
  - Skills this task needs

#### Tips

- On a fixed-fee phase, milestones can carry the payments. See [4.1](#feature-4-1).
- Nobody is assigned on a milestone: it marks the customer's acceptance of the work before it.
- To take someone off a task, hover their avatar and click **×**. The editor asks first, naming the person, the task and the hours. Deleting a task, a team member or a material asks the same way, and **Undo** brings it back until you save.

![Unassign confirmation naming the person, the task and the hours, with Cancel and OK](https://klient.com/wp-content/uploads/2026/11/service-estimates-unassign-confirmation.png)

Unassign asks first

### 2.3 Task templates

Add proven blocks of work from Klient task templates.

#### What it does

The **Templates** tab in the left panel lists Klient task templates. Each one you add becomes a phase of the estimate.

#### Who it's for

Sellers who assemble an estimate from standard service packages.

#### Why use it

Reuse scope your delivery team already trusts instead of rebuilding it per deal.

#### How to Use It

1. In the left panel, open **Templates**.
2. Drag a template onto the plan, or click **+** next to it.
3. Review the new phase and adjust tasks, hours and dates.

### 2.4 Materials

Add products from the price book next to the services.

#### What it does

The **Materials** tab lists products from the standard price book. For each one you set quantity, price, unit cost and discount.

#### Who it's for

Sellers whose deals mix services and products.

#### Why use it

Materials count in the estimate's revenue, cost and margin, and each becomes its own line in the generated record.

#### How to Use It

1. In the left panel, open **Materials**.
2. Add a product.
3. Enter the quantity, price, unit cost and discount.

### 2.5 Open several estimates together

Review several estimates as one deal, with one workload across them.

#### What it does

Shows the combined **Revenue**, **Cost**, **Margin**, **Hours** and **Weeks over 40h**. Each estimate has its own row with hours, revenue and margin, and an **Open alone** link. One workload grid covers all of them.

#### Who it's for

Sellers with multi-project deals, and managers checking whether the team can deliver all of it.

#### Why use it

See the total deal and spot people who are overloaded across projects before you commit.

![Two estimates opened together with combined revenue, cost and margin and one shared workload grid](https://klient.com/wp-content/uploads/2026/11/service-estimates-s5-open-together-scaled.png)

Several estimates, one workload

#### How to Use It

1. On the opportunity's estimates list, select the estimates (or click **Select all**).
2. Click **Open N together**. The header reads, for example, "2 projects together".
3. Switch the grid between **Days**, **Weeks**, **Months** and **Quarters**.
4. Click **Open alone** on a row to work on one estimate.

#### Tips

- The grid colours each cell with the person's other booked work, against their capacity.
- You can edit the estimates together while they are in Pipeline.

### 2.6 Plan with Scopey

Describe the project in plain words, or paste a call transcript, and Scopey builds or changes the plan.

#### What it does

**Scopey** is the AI planning assistant in the left panel. It adds phases, tasks, milestones, roles with hours and links, edits what is there, staffs named people, and answers questions about the plan. Every change is listed under its reply, and the plan saves.

#### Who it's for

Sellers and presales consultants who need a first plan fast, or who just came off a discovery call.

#### Why use it

A priced, staffed first plan in under a minute, built with your own roles, people and templates.

![Scopey panel with a project description, its reply listing the changes, and the plan it built](https://klient.com/wp-content/uploads/2026/11/service-estimates-scopey-plan-placeholders.png)

Scopey builds the plan from a short description

#### How to Use It

1. Open the **Scopey** tab in the left panel. A blank estimate opens on it.
2. Describe the project, for example the scope, the length, the start date and how each phase is billed, then click **Send**. You can also click the microphone and speak.
3. To work from a meeting, click the paperclip and attach the call transcript (a .vtt, .srt or .txt file), or paste it. Scopey takes the scope the customer asked for and replies with what it assumed and any open questions.
4. Ask for changes in plain words: "Add a UAT phase after Build with 40h of QA", "Make Design a fixed-fee phase", "Which phase has the lowest margin?".

#### Tips

- Scopey only deletes when you say remove, delete, drop or replace. A saved change is undone by asking Scopey to put it back.
- It uses the roles of your team and rate cards and never invents one: a role Klient does not have is flagged in the reply.
- Scopey needs the Scopey add-on and Einstein generative AI in your org. Ask your admin if the tab is missing.
- Type **Flex Credits** to see the model calls and tokens this conversation used.

## 3. Staff the estimate

### 3.1 Roles, placeholders and people

Staff the plan with placeholders by role, named people, or customer contacts.

#### What it does

The **People** tab in the left panel lists **Placeholders**, **People**, **Agents** and **Customer** resources. **Agents** are the Project Resources marked **AI Agent**, priced at their cost rate. Drag them onto the plan to staff tasks.

#### Who it's for

Sellers, presales consultants and resource managers.

#### Why use it

Start with roles while the deal is early, then name people as it firms up. Rates and cost follow the person or role.

#### How to Use It

1. In the left panel, open **People**.
2. Drag a placeholder, person or customer contact onto the plan.
3. To swap a team member everywhere, drop a person on that team member.
4. To add a role that is not listed, click **+ New role**.

![People tab with Placeholders, People, Agents and Customer sections](https://klient.com/wp-content/uploads/2026/11/service-estimates-people-tab-agents-section.png)

The People tab: placeholders, people, AI agents and the customer

#### Tips

- Skills you add to a role in the **New role** window are saved on the role in Klient, so they apply to every estimate.

### 3.2 Workload and availability

See under the Gantt who is available, who is short, and who is over capacity.

#### What it does

The workload grid colours each cell against availability: the person's schedule minus holidays and time off, minus booked work and other pipeline work. Over capacity is highlighted.

#### Who it's for

Sellers making delivery commitments, and resource managers protecting the team.

#### Why use it

Check resource availability for presales before you promise dates, not after the deal closes.

#### How to Use It

1. Show the workload in **Hours** or **% capacity**.
2. Turn on **Group by role** to see demand per role.
3. Maximise the Gantt or the Workload to give it more room.
4. Look for highlighted cells: they are over capacity.
5. On a placeholder, a week turns **green** when the people with that role can cover its hours, and **red** when they can't. The colours hold in Days, Weeks and Months; a month with one short week is red.

#### Tips

- People on a pipeline estimate count in forecasting and availability, but nobody is booked until the project leaves Pipeline.

### 3.3 Scheduling patterns

Spread hours across a task the way the work really happens.

#### What it does

Distributes a person's hours on a task with a pattern: split equally, front loaded, back loaded, bell curve or ramp. Each task is fixed effort or fixed duration.

#### Who it's for

Presales consultants and resource managers planning realistic loads.

#### Why use it

A realistic shape avoids false over-capacity peaks and gives delivery a plan it can follow.

#### How to Use It

1. In the workload, use **Set…** to set the hours.
2. Or use **Fill to availability** to load a person up to what they have free.
3. Pick a scheduling pattern for the task.
4. Choose fixed effort or fixed duration.

### 3.4 Skills fit

Match people to the skills each task needs.

#### What it does

Each task can list the **skills this task needs**. Team simulation shows a **Skills fit** card before and after a swap, and its suggestions only propose people with skills at least as good.

#### Who it's for

Presales consultants and resource managers.

#### Why use it

Lower cost without lowering quality: you see when a cheaper team would also be a weaker fit.

#### How to Use It

1. Open a task and set **Skills this task needs**.
2. Click **Simulate team** and compare the **Skills fit** card before and after.

### 3.5 Simulate team

Try another team and see the effect on revenue, cost, margin and skills fit. Nothing changes until you apply.

#### What it does

Opens **Team simulation**. Swap people in bulk or one by one, auto-staff placeholders, and get suggestions that raise margin while keeping quality.

#### Who it's for

Sellers and presales managers tuning margin before the price goes out.

#### Why use it

Protect project margin before the deal closes, with a clear before and after for every swap.

![Team simulation showing replacement suggestions with rate and margin delta and before and after margin cards](https://klient.com/wp-content/uploads/2026/11/service-estimates-s3-simulate-team-scaled.png)

Try another team; nothing changes until you apply

#### How to Use It

1. In the editor header, click **Simulate team**.
2. Choose how to swap:

  - **Swap all by** Region, Location, Practice or Team.
  - **Replace** one person **With** another, then **Swap everywhere**.
  - **Auto-staff placeholders** to name people for open roles.
  - On a team member, open the **Replace with** list: it shows each candidate's rate and margin change.

3. Review **Raise margin, keep quality**: suggestions with the same role, skills at least as good, not overbooked and a known cost. Click **Add all** to take them.
4. Turn on **Keep the client bill rate** if only the cost should change.
5. Compare the **Revenue**, **Cost**, **Margin** and **Skills fit** cards, before and after.
6. Click **Apply N swaps**, or **Reset** or **Cancel**.

#### Tips

- **Swap all by Region** moves only team members whose resource is in the From region, to a resource with the same role in the To region. A placeholder without a region, or a role with nobody in the To region, stays as it is, and the message under the swap names them.
- With **Keep the client bill rate** on, a swap changes the cost only. Off, the bill rate follows the new resource, or the rate card when the resource has none.
- Example: one swap adds $390 of margin and moves the estimate from 47.8% to 48.2%.

### 3.6 Human vs agent effort

Estimate how much of each task people do and how much an AI agent does.

#### What it does

Each task has **Human** and **Agent** effort columns, in hours and dollars (**Human h/$**, **Agent h/$**).

#### Who it's for

Services firms that deliver part of the work with AI agents.

#### Why use it

Price and staff a blended delivery model with both kinds of effort visible.

#### How to Use It

1. In the plan, find the **Human h/$** and **Agent h/$** columns.
2. Enter or review the effort for each task.

## 4. Price and margin

### 4.1 Billing type per estimate

Choose how the estimate is billed; the generated lines follow it.

#### What it does

Each estimate has a billing type: **Time & Material**, **Fixed Fee**, **Installment**, **% Complete** or **Immediate**. A fixed-fee phase can be paid on milestones.

#### Who it's for

Sellers and deal desks setting commercial terms.

#### Why use it

The billing type drives how lines are built: hours times rate for T&M, one fee line per fixed-fee phase.

#### How to Use It

1. Set the billing type on the estimate.
2. For a fixed-fee phase, add milestones with payment amounts to have it paid on milestones.

#### Tips

- A new estimate takes the rate card and billing type from the opportunity first, then from its template.
- Fixed fees come from the phase price or its milestone payments.

### 4.2 Margin and issues ribbon, Details

See revenue, margin against target and staffing issues at a glance; open Details for the breakdown.

#### What it does

The ribbon shows revenue, margin vs target, the over capacity count, hours, and roles that are short (for example, "Developer Short 53.3h"). On an empty plan it says **nothing planned yet**. **Details** opens cards with the full numbers.

#### Who it's for

Sellers, presales managers and deal approvers.

#### Why use it

Know the project margin before the deal closes, and fix staffing gaps before they reach the customer.

![Details panel with revenue, cost, margin against target and team load cards for the estimate](https://klient.com/wp-content/uploads/2026/11/service-estimates-f4-margin-details-scaled.png)

Revenue, cost, margin against target, team load

#### How to Use It

1. Read the ribbon above the plan.
2. Click **Details** to open the cards:

  - **Revenue**
  - **Cost**
  - **Margin**: drag or type the target.
  - **Team load**: the busiest person and week.
  - **Hours**

3. Use **Breakdown** to split the numbers by month, role or team.

#### Tips

- Example: $115,650 revenue, $60,330 cost, 47.8% margin against a 35% target, 730 hours.
- The note "Pipeline: counted in forecasting, nobody is booked yet" reminds you that the team is not committed.

## 5. Generate the commercial record

### 5.1 Generate panel

Preview every line, then generate opportunity products or a Klient Proposal from the estimate.

#### What it does

**Generate from this estimate** offers two records: **Opportunity products** or a **Klient Proposal** (lines per phase and role, and a draft SOW). A preview shows each line, the total and the line count.

#### Who it's for

Sellers preparing the quote or SOW for the customer.

#### Why use it

The commercial record comes straight from the plan, so price and scope always match. Generate again whenever the plan changes.

![Generate panel previewing proposal lines by phase and role with the total and the line count](https://klient.com/wp-content/uploads/2026/11/service-estimates-s2-generate-panel-scaled.png)

Preview every line before you generate

#### How to Use It

1. In the editor header, click **Generate**.
2. Choose **Opportunity products** or **Klient Proposal**.
3. Review the line preview, the total and the line count.
4. Generate the record.

#### How lines are built

| Work | Line |
| --- | --- |
| Time & Material | One line per phase and team member: **PHASE · Role (Person) hours × rate** |
| Fixed-fee phase | One Fee line with its price: "(fixed fee, paid on N milestone(s))" |
| Materials | Each material keeps its own line |

![Generate panel with Opportunity products selected and the grouping choices for the product lines](https://klient.com/wp-content/uploads/2026/11/service-estimates-f5-opportunity-products-scaled.png)

Generate opportunity products

### 5.2 Klient Proposal with draft SOW

Create a Klient Proposal with its lines and a draft SOW from the estimate.

#### What it does

Creates a Klient Proposal in Draft with the account, project, margin %, expected revenue, the proposal lines and a **SOW Details** tab. Each run makes a new version (v2, v3) and keeps the earlier ones.

#### Who it's for

Sellers who send a statement of work estimate with the proposal.

#### Why use it

The SOW starts from the real plan, and every version stays on record for comparison.

![Generate panel confirming Proposal v1 with 11 lines created from the estimate with an Open link](https://klient.com/wp-content/uploads/2026/11/service-estimates-f6-proposal-generated-scaled.png)

Proposal v1 created from the estimate

#### How to Use It

1. Click **Generate**, then choose **Klient Proposal**.
2. Review the lines, then click **Create the Klient proposal**.
3. The panel confirms the result, for example **Proposal v1 · 11 lines · Open**. Click **Open** to view it.
4. Find every proposal from this estimate under **Generated from this estimate**.

![Klient Proposal record in Draft with account, project, margin, expected revenue, proposal lines and SOW Details tab](https://klient.com/wp-content/uploads/2026/11/service-estimates-f7-klient-proposal-record-scaled.png)

The Klient Proposal with its lines and SOW details

#### Tips

- On the proposal, click **Service Estimates** to go back to its estimate.

### 5.3 Opportunity products

Generate opportunity products from the estimate, grouped the way your deal needs.

#### What it does

Creates opportunity products from the estimate. Generating again replaces only the products generated earlier from this estimate; other products on the opportunity stay.

#### Who it's for

Sellers whose forecast and quotes run on opportunity products.

#### Why use it

Opportunity products from a project plan keep the deal amount in line with the scope.

#### How to Use It

1. Click **Generate**, then choose **Opportunity products**.
2. Pick the grouping: one line, by phase, by role, or by person.
3. Review the preview and generate.

#### Tips

- Each generated line keeps the estimate and phase it came from, so several estimates can feed one opportunity.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Service Estimates tab and buttons | Start an estimate | Open the app from the tab, an opportunity or a proposal |
| 1.2 | Estimates of an opportunity | Start an estimate | See every estimate built for a deal |
| 1.3 | New estimate start screen | Start an estimate | Start from a template, a past project or blank |
| 1.4 | Estimates built from opportunity products | Start an estimate | Turn products into estimates |
| 2.1 | Editor and layouts | Plan the work | Plan, staff and price in one screen |
| 2.2 | Phases, tasks, milestones and dependencies | Plan the work | Structure the work and payments |
| 2.3 | Task templates | Plan the work | Add standard phases |
| 2.4 | Materials | Plan the work | Add products to the estimate |
| 2.5 | Open several estimates together | Plan the work | Review a multi-project deal |
| 3.1 | Roles, placeholders and people | Staff the estimate | Staff tasks |
| 3.2 | Workload and availability | Staff the estimate | Check capacity before you commit |
| 3.3 | Scheduling patterns | Staff the estimate | Spread hours realistically |
| 3.4 | Skills fit | Staff the estimate | Match skills to tasks |
| 3.5 | Simulate team | Staff the estimate | Raise margin, keep quality |
| 3.6 | Human vs agent effort | Staff the estimate | Plan blended delivery |
| 4.1 | Billing type per estimate | Price and margin | Set commercial terms |
| 4.2 | Margin and issues ribbon, Details | Price and margin | Check margin against target |
| 5.1 | Generate panel | Generate the commercial record | Preview and generate lines |
| 5.2 | Klient Proposal with draft SOW | Generate the commercial record | Create a versioned proposal |
| 5.3 | Opportunity products | Generate the commercial record | Keep the deal amount in line with scope |

**Total Features: 20**

## Frequently Asked Questions

#### How is a service estimate different from a Klient Proposal or opportunity products?

The estimate is the plan: a Klient project in Pipeline with phases, roles, hours and milestones. From it you generate the commercial record behind the SOW, per estimate: a Klient Proposal or opportunity products. Generate again whenever the plan changes.

#### Do I need Salesforce Revenue Cloud?

No. Klient PSA for Sales works in any Sales Cloud org: an estimate generates a Klient Proposal or opportunity products.

#### Can one opportunity have several estimates?

Yes. Build one per product line or group lines into projects, and open them together. Each generated line keeps the estimate and phase it came from.

#### Does a pipeline estimate book my consultants?

No. People on a pipeline estimate count in forecasting and availability, but nobody is booked until the project leaves Pipeline. Resource Utilization shows pipeline hours once a Project Assignment status is mapped as pipeline.

#### Where do bill rates and prices come from?

From the opportunity's rate card and billing type first, then from the template. Fixed fees come from the phase price or its milestone payments.

#### What happens when I generate again?

Opportunity products generated from this estimate are replaced; other products stay. A Klient Proposal is created as a new version (v2, v3), and earlier ones are kept.

#### How are proposal lines built for T&M versus fixed fee?

For T&M, there is one line per phase and team member with hours and rate. A fixed-fee phase gets one Fee line with its price, and payment milestones give milestone lines. Materials keep their own lines.

## Related Documentation

- [Klient PSA for Sales - Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=service-estimates-quick-start-guide)
- [Klient PSA for Sales - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=service-estimates-admin-guide)
- [Project and Task Templates](https://krowsoftware.my.site.com/featurehub/article?urlName=Project-and-Task-Templates)
- [Milestone Tasks](https://krowsoftware.my.site.com/featurehub/article?urlName=Milestone-Tasks)
- [Build a Project Estimate Using Proposals](https://krowsoftware.my.site.com/featurehub/article?urlName=Build-a-Project-Estimate-Using-Proposals)
