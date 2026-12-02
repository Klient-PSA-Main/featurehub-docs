---
title: "Proposals: Smarter Lightning Layout & Dynamic Buttons - Release Notes - 51.9"
type: "Release Notes"
feature: "Proposals"
category: "Estimates & Forecast"
published: "2026-06-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AQAvKAO"
keywords: "proposal, proposals, lightning page, import from project, refresh from project, create contract, service contract, SOW, layout, dynamic buttons"
---

# Proposals: Smarter Lightning Layout & Dynamic Buttons - Release Notes - 51.9

> The Proposal Lightning page now shows context-aware buttons and a cleaner left-sidebar creation layout in Release 51.9.

*Release Notes · [Proposals](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AQAvKAO)*

---

**Release 51.9 — Update**

# Proposals: Smarter Lightning Layout & Dynamic Buttons

The Proposal Lightning page now adapts to each record's context — surfacing the right actions at the right time and presenting a cleaner creation experience. You'll only see the buttons that make sense for the Proposal in front of you, and creating a new Proposal is more focused.

## What's New

- **Import from Project** — now appears only when the Proposal has *no* Project linked, so the action shows up exactly when it's useful.
- **Refresh from Project** — now appears only once a Project *is* linked to the Proposal.
- **Create Contract** — a new out-of-the-box button that appears only when the Proposal has no Service Contract yet, letting you generate the contract in one click.
- **Cleaner New Proposal screen** — the layout moves from a right sidebar to a left sidebar, so SOW Details no longer sit at the top of the creation screen.
- **Service Contract on the default layout** — the Service Contract field is now included on the default Proposal layout for quick reference.

## 🚨 Upgrade Considerations 🚨

These improvements ship on the **default (out-of-the-box) Proposal Lightning record page and layout**. If your org uses a **customized Proposal Lightning record page**, the new component-visibility rules and the **Create Contract** button will not be applied automatically — an administrator must add the button and replicate the visibility conditions on the custom page. The **Service Contract** field must also be added manually to any customized page layout.

*Release 51.9*
