---
title: "🔥💡 Resource Planner - Skill Filter with Filter Logic & Per-Skill Proficiency - Release Notes - 51.11.1"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjMcKAK"
keywords: "resource planner, skill filter, filter logic, AND OR, parentheses, proficiency, skill grouping, staffing, match all skills"
---

# 🔥💡 Resource Planner - Skill Filter with Filter Logic & Per-Skill Proficiency - Release Notes - 51.11.1

> Combine skills in the Resource Planner Skill(s) filter using your own filter logic — AND, OR and parentheses — plus a proficiency rule per skill.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjMcKAK)*

---

**Release 51.11.1**

# Resource Planner: Smarter Skill Filtering — Combine Skills with Your Own Filter Logic & Proficiency

The Global Resource Planner's **Skill(s)** filter has been upgraded. You can now combine skills using your own **filter logic** — with **AND**, **OR** and parentheses — and filter each skill by a **proficiency percentage**, so you can pinpoint exactly the right people. For example: "someone who knows *Apex*, plus either *French* or *PMP*", or "a Salesforce expert rated above 80%".

![Global Resource Planner Skill(s) filter showing numbered skill rows with Proficiency dropdowns and the Filter Logic field below them containing an expression](https://klient.com/wp-content/uploads/2026/08/resource-planner-skill-filter-logic-r1-numbered-skills-filter-logic-field-scaled.png)

## What's new

- **Say exactly how skills combine.** The Skill filter used to return anyone who had *any* one of the selected skills. Now each skill is numbered, and from the second skill onward a **Filter Logic** field lets you write the combination yourself — for example **{1} AND ({2} OR {3})**.
- **Parentheses do what you expect.** Group skills explicitly instead of relying on the order you added them, so a combination like *{1} AND ({2} OR {3})* and *({1} OR {2}) AND {3}* each mean precisely what they say.
- **All skills by default.** Leave the Filter Logic field empty and every selected skill is required.
- **See the condition before you apply it.** A line below the field restates your logic using the skill names, so you can check it at a glance.
- **Filter by proficiency.** For each skill you can add a rule — **Greater than**, **Less than**, or **Between** a percentage — to match on skill *level*, not just whether the person has the skill.
- **Your saved views remember it.** The skills, their order, your filter logic and every proficiency rule are stored with your saved Resource Planner views and restored whenever you reopen them.

## Write your filter logic

Add skills in the **Skill(s)** filter just as you do today. Each selected skill appears as its own numbered row. As soon as there are two skills, the **Filter Logic** field appears:

- **Leave it empty** — every selected skill is required. A resource must have all of them.
- **Write an expression** — refer to each skill by its number and combine them with `AND`, `OR` and parentheses. For example *{1} OR {2} OR {3}* matches anyone with at least one of the three, and *{1} AND ({2} OR {3})* matches people who have skill 1 plus either skill 2 or skill 3.

Parentheses decide the grouping. Without them, `AND` is evaluated before `OR` — so *{1} OR {2} AND {3}* means *{1} OR ({2} AND {3})*. Add the parentheses whenever you want it read a different way.

If the logic can't be read — a missing operator, unbalanced parentheses, a number that doesn't exist, or a skill you added but never referenced — a short message explains what to correct, and **Apply** waits until it's fixed. Use the **Remove** link beside **Filter Logic** to clear the field and go back to requiring all skills.

## Filter by proficiency level

Each skill row has a **Proficiency** dropdown:

- **Any** (default) — the resource just needs the skill; level doesn't matter.
- **Greater than %** — e.g. Salesforce greater than 80%.
- **Less than %** — e.g. Salesforce less than 40%.
- **Between % – %** — e.g. Salesforce between 40% and 70%.

Proficiency comes from each resource's skill rating. When a resource has more than one rating for the same skill, they are evaluated on their **highest** rating.

![Skill(s) filter with the Proficiency dropdown open showing Any, Greater than, Less than and Between, above the Filter Logic field](https://klient.com/wp-content/uploads/2026/08/resource-planner-skill-filter-logic-r2-proficiency-operators-scaled.png)

## Your saved views keep the logic

When you save a Resource Planner view, the selected skills, their order, your filter logic and every proficiency rule are saved along with it. Reopen or reload the view and everything is restored exactly as you left it — no need to rebuild the filter.

## How to use it

1. Open the **Global Resource Planner** and click the **Filter** (funnel) button.
2. In the **Skill(s)** section, search for and select the skills you need. Each one is numbered in the order you add it.
3. Optionally set a **Proficiency** rule on any skill (Greater than / Less than / Between).
4. From the second skill onward, use the **Filter Logic** field to write how the skills combine — or leave it empty to require them all.
5. Check the line below the field: it restates your logic using the skill names.
6. Click **Apply**. Save the view if you'd like to reuse the same filter later.

## Good to know

- **An empty Filter Logic field means all skills are required.** To match any of the selected skills instead, write it out — for example *{1} OR {2} OR {3}*.
- **An unrated skill counts as 0%.** If a resource has a skill but no proficiency rating, it is treated as 0% — so they match "Less than" rules and are excluded by "Greater than" rules.
- **Removing a skill renumbers the rest.** If your logic then points at a number that no longer exists, the field tells you instead of quietly changing what you asked for.
- **Each skill can be added once** per filter.
- This enhancement applies throughout the **Resource Planner** — the Global Resource Planner (Resource and Role views), the project-scoped Resource Planner, and My Resource Planner. The Resource Request Planner and Compare Resources continue to match any selected skill.
- **Existing saved views** created before this release keep working and keep the logic they were saved with — shown as the equivalent expression in the Filter Logic field — so their results don't change.

*Release 51.11.1*
