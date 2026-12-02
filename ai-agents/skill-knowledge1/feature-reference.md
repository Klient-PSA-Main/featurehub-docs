---
title: "SKILL Knowledge1 - Feature Reference"
type: "Feature Reference"
feature: "SKILL Knowledge1"
category: "AI Agents"
published: "2026-10-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYzhKAG"
keywords: "SKILL Knowledge1, Knowledge Articles, lifecycle, governance, bulk import, Lightning Knowledge"
---

# SKILL Knowledge1 - Feature Reference

> Feature reference for SKILL Knowledge1: a conversational skill that drives MCP Knowledge 1 to run the article lifecycle, governance, and bulk import on any org.

*Feature Reference · [SKILL Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYzhKAG)*

---

Feature Reference

# SKILL Knowledge1 - Feature Reference

Comprehensive reference for every SKILL Knowledge1 capability, organized by workflow. SKILL Knowledge1 is an AI-powered, conversational skill that runs in Claude Code or claude.ai and drives the Klient MCP Knowledge 1 server to create, maintain, govern, and bulk-migrate Salesforce Knowledge Articles. It uses only standard Lightning Knowledge fields, so it works on any Knowledge org. It brings the lifecycle and governance judgment; the article content comes from you.

 1. Foundations

[1.1 Standard Knowledge Only](#feature-1-1) [1.2 The One-Draft Rule](#feature-1-2) [1.3 Find Before You Act](#feature-1-3) [1.4 The articleId vs versionId Split](#feature-1-4)

 2. The Article Lifecycle

[2.1 Create a New Article](#feature-2-1) [2.2 Edit an Existing Draft](#feature-2-2) [2.3 Version a Published Article](#feature-2-3) [2.4 Publish to the Right Audience](#feature-2-4) [2.5 View Version History](#feature-2-5) [2.6 Archive (Retire) an Article](#feature-2-6)

 3. Governance

[3.1 Version vs Edit-Draft Decision](#feature-3-1) [3.2 Audience & Channel Planning](#feature-3-2) [3.3 Stuck / Locked Draft Recovery](#feature-3-3) [3.4 Archive Policy](#feature-3-4) [3.5 Routine Hygiene](#feature-3-5)

 4. Bulk Import / Migration

[4.1 Scope & Field Mapping](#feature-4-1) [4.2 Safe Slug Derivation](#feature-4-2) [4.3 HTML Body Normalization](#feature-4-3) [4.4 Idempotent, Resumable Import](#feature-4-4) [4.5 Gated Bulk Publish & Reconcile](#feature-4-5)

 5. Images

[5.1 Upload & Link Article Images](#feature-5-1)

 6. Lane Discipline & Guardrails

[6.1 The Strict Lane](#feature-6-1) [6.2 The Never Rules](#feature-6-2) [6.3 Requires the MCP Knowledge 1 Server](#feature-6-3) [6.4 Reading Tool Results](#feature-6-4)

---

## 1. Foundations

### 1.1 Standard Knowledge Only

The skill operates entirely on the standard Lightning Knowledge fields every org has, so it works unchanged on any Knowledge base.

#### What it does

Uses only the standard fields: Title, UrlName, Summary, Language, the three channel-visibility flags, and the rich-text body (the server auto-discovers the body field rather than hardcoding a name). It assumes no custom fields, no picklists, and no record types.

#### Who it's for

Any organization running Lightning Knowledge, regardless of how its Knowledge object was customized.

#### Why use it

Standard-only means the skill is portable: the same lifecycle and governance run on any org without configuration. Custom fields, if present, are an optional passthrough, never required.

#### How to Use It

1. Open a conversation in Claude Code or claude.ai with the skill active and the MCP Knowledge 1 server connected.
2. Describe the article you want; the skill maps your content onto the standard fields.
3. If your org added custom fields you want populated, name them and the skill passes them through, but it never requires them.

### 1.2 The One-Draft Rule

Lightning Knowledge allows exactly one Draft per article, and the skill respects that rule on every operation.

#### What it does

Treats the one-draft-at-a-time constraint as the governing rule of the lifecycle. The skill never creates a second draft and never forces a new version when a draft already exists.

#### Who it's for

Anyone editing Knowledge, where most errors trace back to an unexpected open draft.

#### Why use it

Respecting the rule means edits land cleanly instead of failing on a draft conflict, and no stale draft is left blocking the next editor.

#### How to Use It

1. Ask to write or update an article; the skill checks for an open draft before it acts.
2. If a draft exists, it edits that draft rather than creating another.
3. If the article is clean and published, it creates a new version to work in.

### 1.3 Find Before You Act

The skill always resolves an article's current state before creating or editing, so it picks the correct flow every time.

#### What it does

Looks the article up first, by exact URL name or full-text search, and reads back whether it exists, is Online, or has an open draft. That state drives which lifecycle flow runs.

#### Who it's for

Editors who want the right action chosen automatically instead of guessing between create, edit, and version.

#### Why use it

State-first resolution prevents duplicate articles and draft conflicts, and makes every operation predictable.

#### How to Use It

1. Reference an article by URL name, or describe it and let the skill search for it.
2. The skill reports the state: brand-new, published and clean, or has an open draft.
3. It then routes to create, version, or edit-draft accordingly.

#### Tips

- If you do not know the exact URL name, the skill searches by term first, then confirms the match before acting.

### 1.4 The articleId vs versionId Split

The skill keeps the master article ID and the per-version ID straight, because the lifecycle tools expect different ones.

#### What it does

Tracks two IDs: the master **articleId** (starts with kA, stable across all versions) and the per-version **versionId** (starts with ka, one version). Versioning, publishing, history, archiving, and image upload use the articleId; editing a draft uses the versionId.

#### Who it's for

Anyone who has hit a confusing error from passing the wrong ID to a Knowledge operation.

#### Why use it

Using the correct ID for each action is what makes versioning and editing succeed the first time.

#### How to Use It

1. Let the skill capture both IDs when it finds or creates the article.
2. It applies the master articleId to version, publish, history, and archive actions.
3. It applies the versionId only when editing the open draft.

## 2. The Article Lifecycle

The safe lifecycle runs in order: find, create a draft, edit, publish to the right audience, version, and archive. Creating never publishes; publishing is the only action that exposes content to readers.

### 2.1 Create a New Article

The skill creates a brand-new article as a Draft, after confirming the URL name is free.

#### What it does

Creates a Draft from a title, a URL-safe slug, an optional summary, and the HTML body you provide. Creating produces a Draft only; it does not publish. The skill returns both the master article ID and the draft version ID.

#### Who it's for

Authors standing up a new help article, runbook, or FAQ.

#### Why use it

You get a reviewable draft before anything goes live, with the slug verified as free so there is no collision.

#### How to Use It

1. Provide the title and the body content; the skill confirms the URL name is not already taken.
2. It creates the Draft and hands back the article ID and version ID.
3. Review the draft with the skill, then publish it as a separate, deliberate step.

### 2.2 Edit an Existing Draft

When a draft is already open, the skill edits that draft in place rather than creating a new one.

#### What it does

Updates the open draft using its version ID, changing only the fields you name, the body, title, or summary, and leaving everything else untouched.

#### Who it's for

Editors refining work in progress, or picking up a draft left from an earlier session.

#### Why use it

Editing the existing draft honors the one-draft rule and avoids the conflict that creating a second version would cause.

#### How to Use It

1. The skill finds the open draft and reads its version ID.
2. Tell it what to change; it updates only those fields.
3. Publish when the draft is ready.

### 2.3 Version a Published Article

To change a live article, the skill creates a new draft version from it while the current version stays online.

#### What it does

Creates a new draft version from a published article using the master article ID. The current Online version remains live while you edit the new draft. Publishing the new version auto-archives the prior one.

#### Who it's for

Editors updating content that is already published and must stay available during the edit.

#### Why use it

Versioning keeps the live article untouched until the new version is ready, so readers never see a half-finished edit.

#### How to Use It

1. The skill confirms the article is Online with no open draft.
2. It creates a new draft version from the master article ID, optionally starting from the existing content.
3. Refine the draft, then publish; the old version is archived automatically.

#### Tips

- If versioning reports that a draft already exists, the skill switches to editing that draft instead.

### 2.4 Publish to the Right Audience

Publishing goes live and sets exactly who can see the article, so the skill chooses the channel deliberately.

#### What it does

Publishes the draft and writes the standard visibility flags from the channels you choose: **Community** (public / guest, anyone unauthenticated), **Internal** (authenticated internal and portal users), and **Partner** (partner users). Multiple channels can be set at once.

#### Who it's for

Anyone deciding whether an article is public help, an internal runbook, or partner enablement.

#### Why use it

Publishing is the one consequential, public-facing action. Choosing the channel on purpose keeps sensitive content off the public knowledge base.

#### How to Use It

1. Tell the skill the intended audience, or it asks if the audience is unclear.
2. It publishes to the chosen channels: public help to Community, internal procedures to Internal, partner content to Partner.
3. Re-publishing an existing article always creates a new version: the version number goes up and the previous Online version is archived, so it stays in version history. There is no in-place silent edit.

#### Tips

- If anything in the body is sensitive or internal, the skill will not include Community without confirming first.

### 2.5 View Version History

The skill reports the full version history so you can audit what is live and what changed before acting.

#### What it does

Returns the current Draft, the Online version, and all Archived versions with their numbers and dates, drawn from the master article ID.

#### Who it's for

Editors and reviewers auditing an article before versioning, archiving, or answering "what is published".

#### Why use it

Seeing the real history confirms which version is live and prevents acting on a wrong assumption.

#### How to Use It

1. Ask for the version history of an article.
2. The skill returns the draft, the online version, and archived versions with dates.
3. Use it to sanity-check state before any version or archive action.

### 2.6 Archive (Retire) an Article

Archiving takes an article down from every channel, so the skill treats it as a deliberate, confirmed action.

#### What it does

Retires an article on purpose, removing it from all channels. This is break-glass and separate from normal updates, since publishing a new version already archives the prior one automatically.

#### Who it's for

Owners taking an obsolete article out of circulation intentionally.

#### Why use it

A confirmed, explicit archive prevents accidental takedowns and protects version history.

#### How to Use It

1. Ask the skill to retire a specific article; it confirms the correct article ID first.
2. It archives only after you explicitly confirm, then reports that the article is no longer visible on any channel.
3. If a blocking draft exists, the skill surfaces it rather than destroying it silently.

#### Tips

- The skill only deletes a blocking draft when you explicitly confirm it is disposable, because that deletion is permanent.

## 3. Governance

### 3.1 Version vs Edit-Draft Decision

The skill chooses between versioning a clean published article and editing an open draft based on the article's actual state.

#### What it does

Reads the state and applies a clear rule: an open draft means edit that draft; an Online article with no draft means create a new version; no article means create one. It never creates a second draft or forces a version over an existing one.

#### Who it's for

Anyone who has been tripped up by "a draft already exists" errors.

#### Why use it

The right branch every time means edits succeed without retries and the Knowledge base stays clean.

#### How to Use It

1. Ask to update an article; the skill checks its state first.
2. It edits the open draft, versions the clean published article, or creates a new one as appropriate.
3. It explains which path it took so the choice is transparent.

### 3.2 Audience & Channel Planning

The skill plans who should see an article before publishing, and confirms when sensitivity is in doubt.

#### What it does

Maps intent to channels: Community for public help, Internal for staff runbooks and procedures, Partner for partner enablement. It checks whether the body contains anything sensitive before including Community, and supports multiple audiences at once.

#### Who it's for

Owners who need content to reach the right people and stay away from the wrong ones.

#### Why use it

Deliberate audience planning is what stops internal content from landing on the public knowledge base.

#### How to Use It

1. State the audience, or let the skill ask when it is unclear.
2. It maps that to the right channels and flags any sensitivity before going public.
3. If you later re-publish to a different channel set, it tells you the audience has changed.

#### Tips

- When the user clearly describes public-facing help, Community is a reasonable default; in any doubt about sensitivity, the skill confirms first.

### 3.3 Stuck / Locked Draft Recovery

When an article is locked or a draft is stuck, the skill diagnoses the cause and stops rather than destroying history.

#### What it does

On a "you can't perform this action" error, the skill stops, reads the version history, and identifies the likely lock, usually an approval process holding the record or an orphaned draft blocking a new version. It does not delete versions or run recovery Apex.

#### Who it's for

Editors blocked by an approval lock or a draft left in an inconsistent state.

#### Why use it

Diagnosing before acting preserves version history and routes the real fix, an approval or a discarded draft, to the person who can clear it.

#### How to Use It

1. When a version action is refused, the skill pauses and reads the version history.
2. It reports the likely lock in plain terms and what must happen to clear it.
3. Once you clear the lock in Salesforce, it re-checks state and resumes the normal flow.

#### Tips

- An approval process must be approved or recalled by the user or an admin in Salesforce; the skill does not drive approval processes.

### 3.4 Archive Policy

The skill keeps archiving out of routine updates and reserves it for retiring an article on purpose.

#### What it does

Enforces the policy that publishing a new version already auto-archives the old one, so an explicit archive is only for taking an article down for good. It confirms the right article, surfaces any blocking draft, and considers whether a successor or redirect is needed.

#### Who it's for

Owners cleaning up obsolete content without losing history or breaking links.

#### Why use it

A disciplined archive policy prevents accidental takedowns during ordinary edits and leaves readers a path when an article disappears.

#### How to Use It

1. Ask to retire an article only when it should no longer exist for readers.
2. The skill confirms the article ID and checks for a blocking draft.
3. It archives after explicit confirmation and notes whether a "see X instead" successor is warranted.

### 3.5 Routine Hygiene

Whenever it touches an article, the skill suggests small hygiene improvements without changing content silently.

#### What it does

Checks that the Summary is filled and roughly within 160 characters, that the Title is descriptive, that the URL slug is stable, and that no orphaned draft is left behind. These are surfaced as suggestions, not silent edits.

#### Who it's for

Teams that want a tidy, searchable Knowledge base over time.

#### Why use it

Light, opportunistic hygiene keeps search results clean and links stable without anyone running a cleanup project.

#### How to Use It

1. Work on an article as usual; the skill points out a missing summary, an unstable slug, or a left-open draft.
2. Approve the suggestions you want applied.
3. The skill never changes content or audience without your intent.

#### Tips

- Changing a URL slug breaks existing links, so the skill prefers to keep a slug stable once it is set.

## 4. Bulk Import / Migration

Moving a batch of existing content into Knowledge is a distinct, repeatable job. It must be idempotent (safe to re-run), respect the one-draft rule per item, derive stable slugs, and apply audience consistently across the batch.

### 4.1 Scope & Field Mapping

Before touching the org, the skill scopes the source and agrees how each item maps to the standard fields.

#### What it does

Enumerates the source files or list, establishes the count and format, and maps each item to the standard fields: title, derived URL slug, summary, and the HTML body, plus one audience policy for the batch unless the source says otherwise.

#### Who it's for

Teams migrating a folder of HTML or Markdown, an export, or a wiki into Lightning Knowledge.

#### Why use it

Agreeing scope and mapping up front makes the whole run predictable and the field results consistent across every item.

#### How to Use It

1. Point the skill at the source; it reads the files or list and reports the count and formats.
2. Confirm the field mapping and the batch's audience policy.
3. Agree the publish policy, Draft-only for review or create-then-publish, before the run starts.

### 4.2 Safe Slug Derivation

The skill derives a stable, unique, URL-safe slug for every item and keeps a map of source to slug.

#### What it does

Builds each URL name from the title or an explicit slug column: lowercase, non-alphanumerics replaced with hyphens, repeats collapsed, edges trimmed. It keeps slugs meaningful and version-free, and disambiguates any two items that would collide.

#### Who it's for

Migrations where the slug becomes the permanent public link.

#### Why use it

Stable, unique slugs mean re-runs reuse the same link and no two items ever target the same URL name.

#### How to Use It

1. Let the skill derive slugs from titles, or provide a slug column.
2. It records a source-to-slug map in the run log so re-runs stay consistent.
3. It disambiguates collisions, for example by appending a section qualifier.

### 4.3 HTML Body Normalization

The skill normalizes each body to the constrained HTML subset that Salesforce rich-text fields accept.

#### What it does

Converts Markdown to HTML where needed and keeps the safe structure, headings starting at h2 (the Title is the page h1), paragraphs, lists, tables, links, emphasis, and images. It strips scripts, styles, inline event handlers, and full-document wrappers, passing only the body fragment.

#### Who it's for

Anyone importing content authored outside Knowledge that may carry unsupported markup.

#### Why use it

Clean, constrained HTML renders correctly in Knowledge and avoids rejected or broken bodies.

#### How to Use It

1. Provide the source bodies; the skill converts and cleans them.
2. It keeps headings starting at h2 and removes scripts, styles, and document wrappers.
3. It flags relative links it cannot resolve in the run log rather than shipping them broken.

### 4.4 Idempotent, Resumable Import

The skill resolves each item's state first, so a run can stop and restart without double-creating or hitting a draft conflict.

#### What it does

For every item it checks state before acting: not found means create; Online with no draft means it is already imported, so version or skip if unchanged; an open draft from an earlier run means update that draft. Each item's result is recorded in a run log.

#### Who it's for

Large migrations that may be interrupted and resumed.

#### Why use it

State-first import makes the whole batch idempotent and resumable, so re-running picks up exactly where it left off.

#### How to Use It

1. Start the import; the skill processes items in the agreed batch and order.
2. For each item it records the slug, the resulting IDs, the action taken, and any warning.
3. If the run is interrupted, re-run it and each item resumes from its current state.

#### Tips

- The skill never silently truncates a batch; if it caps a trial run, it tells you exactly what was and was not processed.

### 4.5 Gated Bulk Publish & Reconcile

Bulk publishing is gated behind explicit confirmation, and the skill reconciles the run honestly at the end.

#### What it does

If the policy is create-then-publish, the skill confirms before the first bulk publish, then publishes each item to the agreed channels. If the policy is Draft-only, it stops and hands you the list of draft articles for review. It then reconciles and reports created, versioned, skipped, drafts awaiting review, published, and every warning.

#### Who it's for

Owners who need a clear, accountable picture of what a migration actually did.

#### Why use it

Gating the exposure step and reporting skips and warnings honestly keeps the migration safe and auditable.

#### How to Use It

1. For Draft-only, review the drafts the skill hands back before anything goes live.
2. For create-then-publish, confirm the bulk publish; the skill exposes the batch only after you agree.
3. Read the reconciliation summary, which reports skips and warnings rather than implying a clean run.

## 5. Images

### 5.1 Upload & Link Article Images

The skill uploads an image and links it to the article in one step, then points the body at the returned URL.

#### What it does

Uploads a local image as CMS content and links it to the article in a single call, returning a delivery URL used as the image source in the body. It sets meaningful alt text for accessibility and search, and never inlines base64.

#### Who it's for

Authors illustrating articles with screenshots or diagrams.

#### Why use it

One-step upload-and-link keeps images managed in CMS with a stable URL, which is cleaner and more searchable than embedded data.

#### How to Use It

1. Once the article exists, give the skill the image file, a title, and alt text.
2. It uploads and links the image and returns a delivery URL.
3. It uses that URL as the image source in the article body.

#### Tips

- To reuse an image that already exists, the skill queries existing CMS content and links it rather than uploading a duplicate.

## 6. Lane Discipline & Guardrails

### 6.1 The Strict Lane

The skill stays inside Knowledge lifecycle and governance work and declines everything outside it.

#### What it does

Operates in a strict lane. In-lane: find, create, edit, publish, version, archive, audience planning, draft recovery, version hygiene, bulk import, and image upload. Out-of-lane: designing a full multi-article documentation set, generating content with no user input, editing the Knowledge object or schema, and non-Knowledge targets such as WordPress or Coassemble.

#### Who it's for

Teams that want a skill whose scope is clear and predictable.

#### Why use it

A tight lane keeps the skill safe to use and easy to trust.

#### How to Use It

1. Stay within Knowledge lifecycle, governance, and migration requests for the fastest results.
2. If you ask for something out of lane, the skill explains the boundary and points you to the right tool or your Klient Customer Success Manager.

### 6.2 The Never Rules

A small set of hard rules the skill will not break, protecting history and content integrity.

#### What it does

Enforces its never rules: never archive or delete a version as part of a normal update; never set the destructive delete-blocking-draft option without explicit confirmation; and never invent article content, since the wording is always the user's.

#### Who it's for

Admins and owners who need confidence that automated Knowledge work will not damage data or history.

#### Why use it

The never rules protect version history, prevent irreversible deletions, and keep articles grounded in what you actually provided.

#### How to Use It

1. Trust that the skill auto-archives the prior version on publish but never archives or deletes as a side effect of an edit.
2. Provide the content yourself; the skill structures and governs it but never fabricates article text.

#### Tips

- The irreversible delete of a blocking draft happens only after you explicitly confirm that draft is disposable.

### 6.3 Requires the MCP Knowledge 1 Server

The skill is inert without the Klient MCP Knowledge 1 server connected.

#### What it does

Drives all of its actions through the Klient MCP Knowledge 1 server, which owns correctness and enforces every Lightning Knowledge rule. Without that server connected, the skill cannot read or write any Knowledge Article.

#### Who it's for

Anyone setting up the skill for the first time.

#### Why use it

The server is the bridge to Salesforce Knowledge and the guarantor of the rules; it must be in place before the skill can do anything.

#### How to Use It

1. Install and connect the **Klient MCP Knowledge 1 server** from the Customer Community My Products page.
2. Confirm the connection, then ask the skill to create, update, or govern an article.

#### Tips

- The split of responsibility is deliberate: the server owns correctness, the skill owns operational judgment, and the user owns the content.

### 6.4 Reading Tool Results

The skill reads each tool result and reacts to errors with the right corrective flow rather than retrying blindly.

#### What it does

Interprets the JSON every operation returns and acts on failures: "already exists" on create switches to the version flow; "a draft version already exists" switches to editing that draft; "you can't perform this action" signals a likely approval lock and stops; "no rich-text field found" means an admin must add a body field.

#### Who it's for

Editors who want errors handled intelligently instead of with repeated failed attempts.

#### Why use it

Reading and reacting to the actual error keeps operations moving and surfaces true setup problems to the right person.

#### How to Use It

1. Let the skill run the operation; it reads the result rather than assuming success.
2. On a recoverable error it switches flows automatically; on a setup or lock error it stops and explains.
3. It points org-setup issues, such as a missing rich-text body field, to an admin.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Standard Knowledge Only | Foundations | Run on any org using only standard Lightning Knowledge fields |
| 1.2 | The One-Draft Rule | Foundations | Respect exactly one draft per article on every operation |
| 1.3 | Find Before You Act | Foundations | Resolve article state before create, edit, or version |
| 1.4 | The articleId vs versionId Split | Foundations | Use the master ID vs the version ID for the right action |
| 2.1 | Create a New Article | The Article Lifecycle | Create a reviewable draft without publishing |
| 2.2 | Edit an Existing Draft | The Article Lifecycle | Update the open draft in place by version ID |
| 2.3 | Version a Published Article | The Article Lifecycle | Edit a new draft version while the live one stays online |
| 2.4 | Publish to the Right Audience | The Article Lifecycle | Go live and set Community, Internal, or Partner visibility |
| 2.5 | View Version History | The Article Lifecycle | Audit draft, online, and archived versions with dates |
| 2.6 | Archive (Retire) an Article | The Article Lifecycle | Take an obsolete article down from all channels, confirmed |
| 3.1 | Version vs Edit-Draft Decision | Governance | Choose the right flow from the article's actual state |
| 3.2 | Audience & Channel Planning | Governance | Plan who sees an article and confirm before going public |
| 3.3 | Stuck / Locked Draft Recovery | Governance | Diagnose approval locks and orphaned drafts without deleting |
| 3.4 | Archive Policy | Governance | Reserve explicit archive for deliberate retirement |
| 3.5 | Routine Hygiene | Governance | Suggest summary, slug, and orphaned-draft fixes, never silently |
| 4.1 | Scope & Field Mapping | Bulk Import / Migration | Scope the source and map items to standard fields |
| 4.2 | Safe Slug Derivation | Bulk Import / Migration | Derive stable, unique, URL-safe slugs per item |
| 4.3 | HTML Body Normalization | Bulk Import / Migration | Clean bodies to the supported HTML subset |
| 4.4 | Idempotent, Resumable Import | Bulk Import / Migration | Resolve state first so re-runs never double-create |
| 4.5 | Gated Bulk Publish & Reconcile | Bulk Import / Migration | Gate exposure and report the run honestly |
| 5.1 | Upload & Link Article Images | Images | Upload and link an image, then point the body at its URL |
| 6.1 | The Strict Lane | Lane Discipline & Guardrails | Stay within Knowledge lifecycle, governance, and migration |
| 6.2 | The Never Rules | Lane Discipline & Guardrails | Never archive, delete, force-delete a draft, or invent content |
| 6.3 | Requires the MCP Knowledge 1 Server | Lane Discipline & Guardrails | Connect the MCP Knowledge 1 server before use |
| 6.4 | Reading Tool Results | Lane Discipline & Guardrails | React to each error with the right corrective flow |

**Total Features: 24**
