---
title: "Preload Klient Tabs - eLearning"
type: "eLearning"
feature: "Preload Klient Tabs"
category: "Klient PSA Basics"
published: "2026-03-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MFpKAM"
keywords: "preload, elearning, training, course, browser cache, performance, klient tabs"
---

# Preload Klient Tabs - eLearning

> Interactive course on Preload Klient Tabs: what the preload caches and why it makes Klient faster, how to run it, how to fix the browser pop-up blocker, the 24 interfaces it covers, and the administrator setup required.

*eLearning · [Preload Klient Tabs](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MFpKAM)*

---

The first time you open any Klient PSA screen in a session, your browser has to fetch and build it — scripts, styles, component definitions, layouts. That is the pause you feel. Preload Klient Tabs gets that pause out of the way once, at a moment you chose, instead of twenty times across your day.

It opens 24 Klient interfaces in browser tabs, lets them load, and leaves the cached resources behind. You then close the tabs and work normally — faster.

## In this course you'll learn

- What the preload actually does to make Klient faster
- How to run it, and what the dialog is telling you
- Why pop-ups are the one thing that stops it, and how to fix that
- Which 24 interfaces get cached
- What an administrator has to set up first

## What It Does, and Why It Helps

Preload opens every major Klient PSA interface in its own browser tab. Each tab loads and caches that screen's static resources — JavaScript, CSS, component definitions and metadata. Once cached, the next visit to that screen is served from the browser instead of being rebuilt.

The point is **when** the cost is paid. Without preload you pay it screen by screen, at random moments, usually when you are mid-task. With preload you pay it once, deliberately, while you fetch a coffee.

Two consequences worth internalising:

- **You can close the tabs afterwards.** The benefit is the cached resources, not the open tabs. Once loading finishes, close them all — the speed-up stays for the rest of the browser session.
- **It is a per-session, per-browser thing.** Run it once at the start of your working day for the best effect. A different browser, or a fresh session, starts cold again.

## Run It

![The Salesforce Lightning header with the Global Actions menu expanded, showing the Klient Preload option.](https://klient.com/wp-content/uploads/2026/07/preload-klient-tabs-q1-global-actions-menu.png) ![The Preload Klient Tabs dialog showing its description text, the pop-up help image, and the Cancel and Confirm buttons.](https://klient.com/wp-content/uploads/2026/07/preload-klient-tabs-s1-preload-dialog.png)

1. Click the **Global Actions** menu — the **+** icon in the Salesforce header.
2. Select **Klient Preload**.
3. Read the confirmation dialog. It tells you how many tabs are about to open and reminds you about the browser pop-up requirement.
4. Click **Confirm** to go ahead, or **Cancel** to back out.
5. Wait for the tabs to finish — typically **30 to 60 seconds** depending on your connection.
6. Close the tabs. You are done.

The dialog exists precisely so that 24 tabs opening at once is something you expected rather than something alarming. It also carries an inline help image showing where your browser reports blocked pop-ups — which is the next lesson, and the one that actually matters.

If **Klient Preload** is not in your Global Actions menu at all, it has not been added to your Publisher Layout. That is an administrator task, covered in the last lesson.

## Pop-ups — the One Thing That Breaks It

Preload works by asking the browser to open a new window for each interface. Modern browsers treat that as a pop-up and **block it by default**. This is the single most common reason the feature appears not to work.

The symptom is specific and easy to check: **fewer than 24 tabs opened.** If you count a handful instead, your browser silently blocked the rest.

#### How to tell it happened

Look at the address bar for a blocked-pop-up indicator — most browsers show a small icon there rather than an obvious message. The confirmation dialog's help image shows you exactly what that notification looks like, which is why it is worth a glance the first time.

#### How to fix it

Allow pop-ups for your Salesforce domain, then run the preload again. Granting it once for the domain means you will not meet this again on that browser.

#### Why the feature cannot just avoid pop-ups

Caching a screen requires actually loading it, and loading 24 screens means 24 browser contexts. There is no way to warm the cache without the browser opening them — so the permission is inherent to the approach, not an oversight.

## What Gets Cached — the 24 Interfaces

![The Klient Preload action having opened many browser tabs at once to cache the Klient PSA interfaces.](https://klient.com/wp-content/uploads/2026/07/preload-klient-tabs-s2-24-tabs-cached.png)

The preload does not open generic placeholder pages. It queries your org for real sample records — a recent project, a recent task — and builds real URLs from them, so the browser caches the actual layouts and components you will use, not an empty shell.

Because of that, your org needs at least one project and one task record for the record-based pages. If it has none, those tabs may land on a generic page — the core interface caching still happens, you simply get less out of it.

Here is what is covered, by area.

#### Projects and planning

Account list view, the New Project page with its Task Templates tab, a recent project record, the Project Resource Planner, the Global Resource Planner, the Resource Request page, the Project Workspace (Gantt), and the Project Resources list.

#### Tasks and boards

A recent task record, My Work (My Tasks), the Global Kanban board, and the Project Kanban with its side task panel.

#### Time

My Timesheets and Mass Timesheet Approval — the two heaviest screens in most people's week, and the ones where the cold-load pause is most noticeable.

#### Proposals and billing

The Proposals list and a recent proposal, Import Proposal from Project, Mass Invoice Generation, the Invoice list with an invoice PDF preview, and the Invoice Workspace.

#### Configuration

Survey Configuration rounds out the set.

You do not choose a subset — it is all or nothing by design, because the value comes from not having to predict which screen you will need next.

## Administrator Setup

Two things have to be true before anyone can use this.

### Add the global action to the Publisher Layout

![The Salesforce Setup Publisher Layouts page showing Klient Preload being added to Mobile and Lightning Actions.](https://klient.com/wp-content/uploads/2026/07/preload-klient-tabs-a1-publisher-layout-scaled.png)

The **Klient Preload** action only appears in the Global Actions menu if it has been added to the Publisher Layout. If users report that they cannot find it, this is almost always the reason — it is a layout configuration, not a permission problem.

### Check permissions

Users need the appropriate Klient PSA permissions for the interfaces being preloaded. A tab for a screen a user cannot access will not cache anything useful for them.

### Make sure there is data to point at

Because the preload builds URLs from real sample records, an org with no project or task records cannot generate meaningful record-page URLs. In a brand-new or freshly refreshed sandbox, seed a little data first or expect reduced benefit.

You ran the preload and only a few tabs opened instead of 24. What is the most likely cause?

- Your org is missing project and task records
- Your browser is blocking pop-ups for the Salesforce domain
- The Klient Preload action is missing from the Publisher Layout
- You do not have permission to view those interfaces

Preload opens each interface in a new browser window, which browsers treat as a pop-up and block by default. Fewer tabs than expected is the signature symptom — check the address bar for a blocked-pop-up indicator, allow pop-ups for your Salesforce domain, and run it again. (A missing Publisher Layout entry would mean you never saw the action at all.)

You have to leave all 24 tabs open to keep the speed benefit.

- True
- False

False. The benefit is the cached resources, not the open tabs. Once the tabs have finished loading you can close them all — the cache persists for the rest of your browser session.

Why does the preload query your org for a recent project and a recent task?

- To check that you have permission to view them
- To build real URLs, so the browser caches the actual record-page layouts and components you will use
- To decide which of the 24 interfaces to include
- To record which records you opened most recently

Record-based pages are only meaningfully cached if a real record is loaded — a placeholder would not pull the same layouts and components. That is also why an org with no project or task records gets less from the preload, though the non-record interfaces still cache normally.

A user says **Klient Preload** does not appear in their Global Actions menu. What should you check first?

- Whether their browser is blocking pop-ups
- Whether the action has been added to the Publisher Layout
- Whether the org has project and task records
- Whether they have already run it this session

The action only shows up if an administrator has added it to the Publisher Layout. Pop-up blocking is a different failure — there the action is visible and runs, but too few tabs open.

Which of these are among the 24 interfaces the preload caches? Select all that apply.

- My Timesheets and Mass Timesheet Approval
- The Project Workspace (Gantt) and the Global Kanban board
- Mass Invoice Generation and the Invoice Workspace
- The Project and Global Resource Planners
- Your Salesforce Setup and user administration pages

The preload covers Klient PSA working interfaces across projects and planning, tasks and boards, time, proposals and billing, plus Survey Configuration — not Salesforce Setup. It is deliberately all-or-nothing, because the value is in not having to predict which screen you will open next.
