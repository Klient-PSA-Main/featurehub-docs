# Public Project Workspace

**Category:** Customer Collaboration · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Public%20Project%20Workspace)

> Share real-time project Gantt charts with clients and partners through secure, read-only workspace URLs. No Salesforce licenses required for external viewers.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 3 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [Public Project Workspace - External Project Collaboration for Salesforce PSA](feature-spotlight.md) — Share real-time project Gantt charts with clients and partners through secure, read-only workspace URLs. No Salesforce licenses required for external viewers.

## Quick Start Guide

- [Public Project Workspace - Quick Start Guide](quick-start.md) — Share live project visibility with external stakeholders in minutes. Select a preset, generate a workspace URL, and share it with clients or partners.

## Feature Reference

- [Public Project Workspace - Feature Reference](feature-reference.md) — Comprehensive documentation for all Public Project Workspace capabilities: site configuration, guest user permissions, Klient Presets, URL generation, and guest

## Admin Guide

- [Public Project Workspace - Admin Guide](admin-guide.md) — Setup, configuration, and troubleshooting guide for Public Project Workspace. Covers Salesforce Site creation, guest user licensing, permissions, field sets, an

## Release Notes

- [💡 Public Project Workspace - Resource Workload Shown to Guests Fix - Release Notes - 51.14](release-notes/public-project-workspace-resource-workload-shown-to-guests-fix-release.md) — Guests viewing a Public Project Workspace no longer see Resource Workload, so clients can't tell how busy your team is. It stays hidden even when the project's 
- [Public Project Workspace - Guest User FLS Warning on Preset Fields - Release Notes - 51.9](release-notes/public-project-workspace-guest-user-fls-warning-on-preset-fields-relea.md) — Fixed: Preset columns in the Public Project Workspace were silently hidden for guest users when field permissions restricted access. Internal users now see a wa
- [Public Project Workspace - Release Notes](release-notes/public-project-workspace-release-notes.md) — Public Project Workspace enables organizations to share live project data with external stakeholders through secure, read-only workspace URLs without requiring 

## FAQ

- [Can external users edit project data through the workspace?](faq/can-external-users-edit-project-data-through-the-workspace.md) — No. The workspace is strictly read-only. Guest users cannot create, edit, or delete tasks.
- [Can I use the same Salesforce Site for Public Project Workspace and other Klient features?](faq/can-i-use-the-same-salesforce-site-for-public-project-workspace-and-ot.md) — Yes. A single Klient PSA site can serve multiple features, requiring only one guest user license.
- [Do external users need Salesforce licenses to access the Public Project Workspace?](faq/do-external-users-need-salesforce-licenses-to-access-the-public-projec.md) — No. External stakeholders access the workspace through a public URL powered by Salesforce Sites without needing a Salesforce account.
- [How do I control which data external users can see in the workspace?](faq/how-do-i-control-which-data-external-users-can-see-in-the-workspace.md) — Data visibility is controlled through three layers: Klient Presets, Guest User field sets, and Salesforce field-level security.
- [How is Public Project Workspace different from the Project Status Report feature?](faq/how-is-public-project-workspace-different-from-the-project-status-repo.md) — Project Status Report generates point-in-time PDF summaries. Public Project Workspace provides a live, interactive Gantt chart accessible via URL.
- [What causes Authorization Required errors when external users open the workspace URL?](faq/what-causes-authorization-required-errors-when-external-users-open-the.md) — Authorization Required errors occur when the site guest user is missing a Klient PSA license or the Klient Guest User permission set.
- [Why are the Public Project Preset and Public Project Workspace fields not visible on my Project page?](faq/why-are-the-public-project-preset-and-public-project-workspace-fields.md) — If upgrading, add the fields to the Project Lightning Record Page manually. New installations include them automatically.
