---
title: "STAFFY1 - Can STAFFY1 create or change records without my approval?"
type: "FAQ"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2jFKAS"
keywords: "STAFFY1 approval, AI agent safety, approval gated writes, human in the loop, Agentforce safety, confirm before write"
---

# STAFFY1 - Can STAFFY1 create or change records without my approval?

> No. Every STAFFY1 action that writes to Klient PSA previews the change first and applies it only after you explicitly confirm that specific preview.

*FAQ · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2jFKAS)*

---

## Question

Can STAFFY1 create or change records without my approval?

## Answer

No. Every STAFFY1 action that writes to Klient PSA previews the change first and applies it only after you explicitly confirm that specific preview.

**No.** Every STAFFY1 action that writes to Klient PSA previews the change first and applies it only after you explicitly confirm that specific preview.

Agreement to an earlier, unrelated question is never carried forward as approval, which is why STAFFY1 sometimes asks again even when you have already said yes to something else.

**For bulk assignments, the gate is enforced on the server**, not only in the conversation. An approval is accepted only when the same proposal set was previewed first and carries the confirmation code issued with that preview. STAFFY1 cannot write a proposal set you never saw, and it cannot reuse an approval from a different set.

**Destructive operations are held to a stricter standard:**

- **Removing a resource from a project** deletes their task assignments, requests and scheduled hours for that project, so the preview lists every dependent record before you confirm.
- **Deleting scheduled hours** works the same way, and a very wide deletion scope is restated before the preview is even shown.

14 of STAFFY1's 30 actions are read-only and cannot write at all, including capacity scans, forecasts, staffing gap reports, match proposals, conflict checks and the full staffing review. Match proposals in particular are just proposals: nothing exists in your records until you approve them.
