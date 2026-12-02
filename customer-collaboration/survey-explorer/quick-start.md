---
title: "Survey Explorer - Quick Start Guide"
type: "Quick Start Guide"
feature: "Survey Explorer"
category: "Customer Collaboration"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGUTKA4"
keywords: "survey explorer, survey reporting, survey results, getting started, NPS score, CSAT score, response rate, survey trends, Klient PSA surveys, read survey results"
---

# Survey Explorer - Quick Start Guide

> Get started with Survey Explorer in five minutes: open the workspace, pick a survey, set one time period and scope, and read the Responses, Insights, Trends and Breakdown tabs.

*Quick Start Guide · [Survey Explorer](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGUTKA4)*

---

Quick Start Guide

# Survey Explorer

Survey Explorer reads your Klient survey answers back to you — scores, comments, response rates and trends — without building a single report or dashboard. In about five minutes you will know how to open the workspace, scope it to the period and customer you care about, and read the results.

### In This Guide

- [1. Getting Started](#getting-started)
- [2. Basic Usage](#basic-usage)
- [3. Key Features](#key-features)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Getting Started

### Open Survey Explorer

1. Click the **App Launcher** (grid icon)
2. Search for **Klient Survey Explorer**
3. Click to open

The workspace has two panels. On the left is the list of your surveys. On the right are the results for whichever survey is selected — everything on the right always belongs to that one survey, so picking the survey is always your first move.

### Pick a survey

1. Type a survey name or part of its description into **Search surveys**
2. Narrow the list further if you need to:

  - **Type** — **All Types**, **NPS** or **CSAT**
  - **Status** — **All Statuses**, **Active** or **Inactive**
  - **Sort by** — **Name (A-Z)**, **Most responses** or **Recently modified**

3. Click the survey you want. Its results load in the right panel.

## 2. Basic Usage

### Task A: Set the period and scope you care about

One filter bar sits above the results, holding two groups of controls: the period controls (**Time period**, **Response status**, and **From** / **To** when you pick **Custom Range**) and the scope controls (**Account** and **Project**). Set it once — it drives every tab and every export on the screen.

1. Choose a **Time period**:

  - **This Week**
  - **Last Week**
  - **Last Month**
  - **Last 3 Months**
  - **Last Year**
  - **Custom Range** — then set **From** and **To**
  - **All Time**

2. Set **Response status** to **All Statuses**, **Completed**, **Sent** or **Draft**.
3. Pick an **Account** and a **Project**. Both lists show only the accounts and projects that actually have responses in the period you chose, each with its count beside it — so an empty result is never a surprise. Leave them at **All accounts** and **All projects** to see everything.
4. Choosing an account narrows the project list to that account's projects. If a choice no longer has responses after you change the period, it resets on its own and the screen tells you.

![Survey Explorer with the shared filter bar (Time period, Response status, Account and Project) above the Responses tab.](https://klient.com/wp-content/uploads/2026/11/survey-explorer-shared-filter-bar-period-and-scope.png)

### Task B: Read the results

1. Open the tab that answers your question:

  - **Responses** — every response in the window, one per row, with **Status**, **Contact**, **Account**, **Project**, **Sent** and **Answered**. Click a column heading to sort, and expand a row to read that person's answers.
  - **Insights** — a card for each question, plus the response rate for the window.
  - **Trends** — the same measures plotted over time.
  - **Breakdown** — the same results grouped by **Account**, **Project** or **Project owner**.

2. On **Insights**, use the pills to show only the card types you want: **NPS**, **CSAT**, **Emoji**, **Picklist & Multi-select** or **Text**. Click **Show all cards** to bring them all back.

![The Insights tab of Survey Explorer with the response rate tile above cards for each NPS, CSAT, Emoji, Picklist and Text question.](https://klient.com/wp-content/uploads/2026/11/survey-explorer-insights-tab-response-rate-and-question-cards.png)

## 3. Key Features

#### Response rate

Completed responses measured against everything that went out. It always reports across all statuses on purpose, so it will not move when you change **Response status** — a rate measured only over completed responses would read 100% every time.

#### A card per question type

Each question gets the treatment that suits it. Rating questions get a score. **Picklist & Multi-select** and **Emoji** questions get a distribution — never an invented score, because their options have no ranking. **Text** questions get an answer rate and the comments themselves.

#### Trends over time

Plot **Response rate**, **NPS** or **CSAT** by **Week**, **Month**, **Quarter** or **Year**, so you can see whether the numbers are moving rather than just where they stand today.

#### Export

Every tab exports what is on screen to a CSV file for the current window: **Export responses**, **Export insights**, **Export trends** and **Export breakdown**.

## 4. Quick Reference

| Action | How |
| --- | --- |
| Open the workspace | **App Launcher → Klient Survey Explorer** |
| Find a survey | Type into **Search surveys**, then narrow with **Type**, **Status** or **Sort by** |
| Change the period | Set **Time period** in the filter bar (use **Custom Range** with **From** and **To** for exact dates) |
| Scope to one account | Set **Account** in the filter bar, then optionally **Project** |
| See the comments in full | **Insights** tab → the **Text** card for that question |
| Sort the responses | **Responses** tab → click a column heading, click again to reverse |
| Read one person's answers | **Responses** tab → expand the row |
| Export what you see | Click **Export responses**, **Export insights**, **Export trends** or **Export breakdown** on the tab you are viewing |

## 5. Troubleshooting

### Common Issues

#### Issue: I cannot find the Klient Survey Explorer tab

**Cause:** The tab is available to you but may not have been added to the app you are working in.

**Solution:**

1. Click the **App Launcher** and search for **Klient Survey Explorer** — the tab opens from there even when it is not pinned to your current app.
2. If nothing comes back at all, ask your Salesforce administrator to make the tab available to you.

#### Issue: My survey shows no results

**Cause:** The **Time period**, or the **Account** and **Project** scope, excludes the responses you are looking for.

**Solution:**

1. Set **Time period** to **All Time** to rule out the date window.
2. Reset **Account** to **All accounts** and **Project** to **All projects**.
3. Check **Response status** — if it is set to **Completed**, responses still sitting at **Sent** or **Draft** are hidden. Switch to **All Statuses** to see everything.

#### Issue: The response rate did not change when I filtered by status

**Cause:** This is intended. The response rate compares completed responses against everything that was sent, so it has to look at every status. A rate measured only over completed responses would always read 100% and tell you nothing.

**Solution:**

1. No action is needed — the rate always covers all statuses, and the screen says so while a status filter is on. Every other figure on the tab does respect **Response status**.
