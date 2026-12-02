# SKILL Touchpoint1

**Category:** AI Agents · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=SKILL%20Touchpoint1)

> Paste a call transcript and get the follow-up email, the minutes and the to-dos — then sync those to-dos into tracked Klient PSA tasks, one confirmation at a time.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 3 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [SKILL Touchpoint1: Your Customer Call, Written Up Before You Close the Laptop](feature-spotlight.md) — Paste a call transcript and get the follow-up email, the minutes and the to-dos — then sync those to-dos into tracked Klient PSA tasks, one confirmation at a ti

## Quick Start Guide

- [SKILL Touchpoint1 - Quick Start Guide](quick-start.md) — Get started with Klient SKILL Touchpoint 1: write a follow-up from a transcript, produce meeting minutes, build a meeting-prep brief, and sync action items into

## Feature Reference

- [SKILL Touchpoint1 - Feature Reference](feature-reference.md) — SKILL Touchpoint1 is the Customer Success copilot for Klient PSA: follow-ups and minutes from a transcript, meeting-prep briefs, and action items synced into tr

## Admin Guide

- [SKILL Touchpoint1 - Admin Guide](admin-guide.md) — Admin guide for Klient SKILL Touchpoint 1: install on the required MCP Data 1 server, enable Case data for meeting prep, set permissions, configure Agent Instru

## Release Notes

- [SKILL Touchpoint1 - Release Notes - 1.1.0](release-notes/skill-touchpoint1-release-notes-1-1-0.md) — First release of Klient SKILL Touchpoint 1 — the Customer Success skill. Follow-ups and minutes from a transcript, meeting-prep briefs, and action items synced 
- [SKILL Touchpoint1 - Hosted Connector Fix - Release Notes - 1.1.2](release-notes/skill-touchpoint1-hosted-connector-fix-release-notes-1-1-2.md) — The skill now finds its tools when MCP Data1 is connected through claude.ai as a connector, not only on a local install.
- [SKILL Touchpoint1 - claude.ai Upload Fix - Release Notes - 1.1.1](release-notes/skill-touchpoint1-claude-ai-upload-fix-release-notes-1-1-1.md) — Before, uploading the skill to claude.ai failed with "field 'description' in SKILL.md must be at most 1024 characters". Now the skill uploads, for one user or f

## FAQ

- [Can I make SKILL Touchpoint 1 write in our voice for a specific account?](faq/can-i-make-skill-touchpoint-1-write-in-our-voice-for-a-specific-accoun.md) — Yes. Write guidance in the record's Agent Instructions field and the skill follows it — read task first, then project, then resource, most specific wins.
- [Can SKILL Touchpoint 1 send the follow-up email for me?](faq/can-skill-touchpoint-1-send-the-follow-up-email-for-me.md) — If your AI client has a Gmail connector, yes — after you approve the draft. Without one it drafts and you send. Chatter is always draft-only.
- [Can SKILL Touchpoint 1 turn my action items into project tasks?](faq/can-skill-touchpoint-1-turn-my-action-items-into-project-tasks.md) — Yes. Each to-do is matched against the project's existing tasks and either updated or created — one at a time, with your confirmation on each.
- [Does SKILL Touchpoint 1 read my recording or transcript file?](faq/does-skill-touchpoint-1-read-my-recording-or-transcript-file.md) — Paste the text. The skill has no attachment-reading tool, so give it the transcript or notes directly rather than pointing at a file.
- [What do I need installed to use SKILL Touchpoint 1?](faq/what-do-i-need-installed-to-use-skill-touchpoint-1.md) — The Klient MCP Data 1 server, 1.2.0 or later recommended. Gmail and Google Calendar connectors are optional and add sending and invite reading.
- [Why is Case Insights missing from my meeting-prep brief?](faq/why-is-case-insights-missing-from-my-meeting-prep-brief.md) — Case data sits outside the MCP server's default scope. An administrator enables it with KLIENT_MCP_EXTRA_READABLE=Case; until then the block is omitted rather t
- [Will SKILL Touchpoint 1 ever delete my tasks or records?](faq/will-skill-touchpoint-1-ever-delete-my-tasks-or-records.md) — No. It creates and updates only, never in bulk off generated content, and never without your confirmation on each item.
