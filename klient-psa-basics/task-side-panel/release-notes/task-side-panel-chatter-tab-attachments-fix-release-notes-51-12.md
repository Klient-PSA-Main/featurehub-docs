---
title: "Task Side Panel - Chatter Tab Attachments Fix - Release Notes - 51.12"
type: "Release Notes"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BNEDKA4"
keywords: "task side panel, chatter tab, image attachment, file preview, magnifier, attachment card, select a file from Salesforce, file picker, refused to connect, Klient PSA"
---

# Task Side Panel - Chatter Tab Attachments Fix - Release Notes - 51.12

> Attachments on the Chatter tab of the Task Side Panel now preview, open and attach correctly.

*Release Notes · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BNEDKA4)*

---

Release 51.12 — Fix

# Task Side Panel: Chatter Tab Attachments

Attachments on the **Chatter** tab of the Task Side Panel now preview, open and attach correctly.

- **Image preview:** before, the magnifier sent the main browser window to the Workspace; now, it opens the preview.
- **Attachment filename:** before, clicking it showed a broken icon and a "refused to connect" error; now, the file opens.
- **Attachment card:** before, it was too narrow to read; now, the filename and file size show in full.
- **Select a file from Salesforce:** before, the file picker didn't work; now, you can attach a stored file to the task's Chatter with a message.

#### 🚨 Upgrade Considerations 🚨

- Admin action: if you grant class access only through your own permission sets, add the KlientChatterFeedController Apex class to them, or Select a file from Salesforce won't work on the Chatter tab.

*Release 51.12 — October 7, 2026*
