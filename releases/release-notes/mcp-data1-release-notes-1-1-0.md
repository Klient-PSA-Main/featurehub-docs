---
title: "MCP Data1 - Release Notes - 1.1.0"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BAnFKAW"
keywords: ""
---

# MCP Data1 - Release Notes - 1.1.0

> MCP Data1 1.1.0 lets the purpose-built tools write any field — including your org's own custom fields — in a single call, plus a configurable object scope for the generic tools.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BAnFKAW)*

---

Release 1.1.0 — Feature Update

# MCP Data1 — What's New in 1.1.0

Every field is now available through the purpose-built tools — including the custom fields your org added.

#### What's New

The tools that create and update Klient PSA records can now write **any** field on that record, including the **custom fields your own org added**. A project can be created *and* linked to a custom Opportunity lookup in a single call. This release also makes the **object scope configurable**, so an administrator can let the general-purpose tools reach neighbouring Salesforce objects. The tool count is unchanged at 34, and every existing call behaves exactly as before.

### New Capabilities

- **Every field, including your custom ones — `extraFields`** — The 15 tools that create or update a record accept a new optional `extraFields` map: any other writable field on that record, keyed by its Salesforce API name. So `createProject` can set a custom `Opportunity__c` lookup, a cost centre, or a delivery region **in the same call that creates the project**. Previously each tool could write only the fields it named, which meant a **required** custom field made the create fail outright and forced you onto the general-purpose tools, losing the name-based lookup, live picklist validation and duplicate protection that make the purpose-built tools worth using.
- **One call, so the record is never half-right** — Because the custom field travels with the record that is being created, there is no window in which the project exists unlinked, and a required custom field is satisfied by the initial save.
- **Configurable object scope** — An administrator can open further Salesforce objects for the general-purpose tools (`queryRecords`, `getRecord`, `createSObject`, `updateSObject`) per deployment, using `KLIENT_MCP_EXTRA_READABLE` and `KLIENT_MCP_EXTRA_WRITABLE`. Accepts a comma-separated list of API names, a trailing wildcard for a namespace, or `*` for everything. **Defaults are unchanged** when neither is set. The purpose-built PSA tools are unaffected.
- **Time entries accept a custom-field-only edit** — `updateTimeEntry` previously insisted on hours, a comment, or the billable flag. It now accepts an update that changes only custom fields.

### Which Tools

`extraFields` is available on every tool that creates or updates a record: `createProject`, `updateProject`, `createTask`, `updateTask`, `createResource`, `updateResource`, `assignResourceToProject`, `assignResourceToTask`, `updateProjectAssignment`, `updateTaskAssignment`, `setWeeklySchedule`, `updateWeeklySchedule`, `createTaskSection`, `addTimeEntry` and `updateTimeEntry`. Use `describeKlientObject` to discover the API names of the fields on any Klient PSA object, including your own.

### Protections Are Unchanged

- **Named parameters still win, and a conflict is refused.** The fields a tool names keep their validation — account lookup by name, live picklist checks, duplicate protection. If you set the same field through both a named parameter and `extraFields` with different values, the call is **refused and names the field** rather than quietly picking one.
- **Formula and rollup fields, record ownership, and record Ids are still refused** before any call reaches Salesforce.
- **There are still no delete operations** anywhere in Klient MCP.
- **Every write still runs as the signed-in Salesforce user**, so their field-level security, validation rules and sharing decide the outcome. Widening the object scope grants nobody any access they did not already have.

#### Upgrade Considerations

A drop-in update. Replace the product file and restart your AI client — or rebuild and redeploy your container image if you run the hosted mode. Your sign-in carries over and there is nothing to re-authorize. `extraFields` is optional, so existing instructions and saved prompts keep working unchanged.

**One setup note if you link projects to Opportunities.** Writing a custom `Opportunity__c` lookup on a project needs no configuration. If you also want your assistant to find the opportunity *by name* rather than being given its record Id, an administrator adds `KLIENT_MCP_EXTRA_READABLE=Opportunity` — the steps are in the MCP Data1 **Admin Guide**.

This release also includes the configurable object scope that was prepared as 1.0.6 and never shipped on its own.

*Release 1.1.0 — August 26, 2026*
