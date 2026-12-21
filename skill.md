# Strata 4A MCP Coding Agent Skill

Add this file to a third-party coding agent (Claude Code, Cursor, Windsurf, VS Code Copilot, Antigravity) that is connected to the **Strata 4A MCP** server, which Strata exposes through the Atlassian MCP server with the Forge `rovo:mcp` module.

## Purpose

Ground every code change in the team's living 4A architecture (Business, Application, Data, Technology) kept in Jira, and report architectural changes back so the baseline never rots.

## Connecting

1. Install Strata on the Atlassian site, open **Strata 4A Studio** in the Jira project, and create its 4A baseline: **Bootstrap from this Jira project**, **Load the demo scenario**, or start an empty model.
2. A site admin opens [Atlassian Administration](https://admin.atlassian.com) > **Apps** > **Sites** > the site > **Connected apps** > **strata** > **Details**, and under **Tools** clicks **Enable tools**.
3. Connect your agent to `https://mcp.atlassian.com/forge/3c846c28-8431-4337-b833-bc58936374f5` over HTTP with OAuth, and pick the site where Strata is installed. For Claude Code: `claude mcp add --transport http strata https://mcp.atlassian.com/forge/3c846c28-8431-4337-b833-bc58936374f5`, then `/mcp` to authenticate.
4. The tools below appear under the server named **Strata 4A MCP**.

## Tools

| Tool | Verb | Use it |
| :--- | :--- | :--- |
| `get-4a-context` | GET | Before editing code for any Jira issue. With an issue key it returns that issue's blast radius, read live from Jira: every node the change modifies, builds on, or can break, each with a `role`, its contracts, and its open P1 bugs, plus the dependencies between them, the enabled guardrails, and pending drift. Without one, or for an issue that is not linked yet, it returns the whole baseline. With an issue key it also returns `issue`: its type, summary, description, and components. |
| `analyze-blast-radius` | GET | Before changing cross-service boundaries or data entities, and before calling work ready to ship. Returns the Ship Confidence Score (0-100), verdict, the state of every guardrail, and, when the Teamwork Graph is available, the Atlassian Goals at stake and `nearbyWork`: other open work on the nodes the change modifies, the Goals it serves, and who is assigned to it. Only an assignee is working on an item; an item without one is unassigned, and a node's `ownerName` owns the node, not its items. |
| `link-issue-to-4a` | UPDATE | When an issue is UNMAPPED or `get-4a-context` says it is not linked. Adds `strata-<nodeId>` labels for the nodes the issue changes and returns its score. Only after the engineer agrees to the nodes. |
| `decompose-epic-by-4a` | CREATE | To split an Epic into stories aligned with Application, Data, and Technology boundaries. Drafts only, unless `createInJira` is `true`. Stories that already exist are listed in `alreadyExisting` and never created twice. After creating stories it re-scores the Epic and returns `scoreBeforeCreating` with the new `shipConfidenceScore`. |
| `triage-bug-to-4a` | GET | To find the most likely root-cause component of a defect and its upstream business impact. `rootCauseNode` is null when nothing in the bug matches the baseline. |
| `check-code-change` | GET | Before opening a pull request. Pass the `apis`, `tables`, and `dependencies` ("From -> To") your diff touches, and the `issueKey`. Returns `verdict` (`CONSISTENT` or `NEEDS_REVIEW`), the `touchedNodes` with the contracts to keep, and `findings`: schema-guarded tables, API operations no contract lists (method and whole path), components and dependencies the baseline does not model (in that direction) (each with a `driftDraft` you can send to `report-arch-drift` as is), and nodes outside the issue's blast radius. Read-only. |
| `report-arch-drift` | CREATE | After adding a service, API, table, queue, cache, or dependency, or changing a contract. Reporting the same change twice returns `ALREADY_QUEUED` instead of a duplicate. |
| `apply-guardrail-fix` | CREATE | When the engineer asks to clear a guardrail whose evidence is missing. Creates the child issue the rule requires (schema migration story, compliance sign-off, cross-tier load validation, or a custom guardrail's evidence) and returns the new score. The guardrail is then PLANNED; it passes when that issue is Done. |

Every tool returns JSON with a `status`. When `status` is `ERROR`, show the `message` to the engineer and do not invent results. The most common error is a project without a baseline: ask the engineer to open Strata 4A Studio in that Jira project and create one first (bootstrap it from Jira, load the demo scenario, or start an empty model).

## How issues map to architecture

Strata links Jira issues to 4A nodes with plain Jira labels named `strata-<nodeId>`, for example `strata-aa-payment-core`. In a project whose baseline was bootstrapped from Jira, an issue is also linked through its Jira components and its Epic, with no label at all. When you pass an `issueKey` without a `summary`, Strata reads the issue live, including its labels, components, sub-tasks, and Epic children. Prefer passing the issue key over paraphrasing it.

## Roles and guardrail states

Every node in a blast radius has a `role`:

- `CHANGED`: the issue is linked to it, or it directly realizes a linked business capability. This is where you write code.
- `DIRECT_DEPENDENCY`: a changed node reads, writes, calls, or runs on it. Its contracts bind your change.
- `INDIRECT_DEPENDENCY`: further down the stack.
- `DEPENDENT`: it relies on a changed node. It can break if you break a contract.

Every guardrail check has a `state`:

- `FAILED`: the evidence is missing, or P1 bugs are open.
- `PLANNED`: the evidence issue exists in Jira but is not Done. It costs half the points.
- `PASSED`: the rule does not apply, or its evidence is Done.

An issue is READY only when nothing is FAILED or PLANNED, its scope is linked in Jira, and its open P1 bugs were read from Jira completely and recently. Creating a ticket never makes a change ready; finishing the work does. When every check passed but the scope or the Jira data is in doubt, the verdict is CAUTION with `basis.readyWithheld: true`, and `basis.caveats` (or `dataCaveats` from `get-4a-context`) says why. Evidence whose summary reports a failure ("Load test failed at 2k rps") never counts, whatever its labels or status.

## Mandatory four-step loop

### 1. Pull context before writing code

1. Call `get-4a-context` with `{ "issueKey": "FIN-101" }`. The project key is derived from the issue key.
2. If the result has `scope: "PROJECT"` and a `scopeNote`, the issue is not linked to any node yet. Read `issue.summary` and `issue.description`, tell the engineer which nodes that text changes and why (start from `suggestedNodeIds` when present, but check them), or that none do, and call `link-issue-to-4a` once they agree. Sharing a project or an Epic with other work is not a reason to link a node. Then call `get-4a-context` again.
3. Read the contracts of every returned node, and the `contract` on every returned edge. Pay attention to:
   - API contracts on `CHANGED` and `DIRECT_DEPENDENCY` Application (`AA`) nodes
   - `requiresSchemaReview: true` on Data (`DA`) nodes, which means any schema change needs its own expand-and-contract migration story
   - `openBugCount` greater than zero on anything that is not a `DEPENDENT`, which blocks the change until those P1 bugs are resolved
   - `DEPENDENT` nodes: you do not change them, but they call what you change
4. If the change crosses service or data boundaries, call `analyze-blast-radius` with the same issue key and tell the engineer about every `FAILED` `BLOCKER` check before you change production schemas. Each check that has not passed has a `fix`: `RESOLVE_ISSUES` lists the issues people have to finish (open bugs, or planned evidence); `CREATE_ISSUE` can be applied with `apply-guardrail-fix` once the engineer agrees.

### 2. Implement within the contracts

- Keep the idempotency, precision, compatibility, and security contracts returned in step 1.
- When you touch a schema-guarded `DA` entity, ship the migration and its rollback with the change, and make sure a migration story that names the entity exists under the Epic. The schema guardrail is planned when Strata finds one and passes when it is Done.

### 3. Check the diff before you open the pull request

Call `check-code-change` with the issue key and what your diff touches: `apis` (for example `POST /v3/payments/settle`), `tables` (for example `order_ledger.fx_rate`), and `dependencies` (for example `Payment-Core -> Redis Cluster`). Fix what you can in the code, tell the engineer about every `WARNING` finding, and use its `driftDraft` in the next step.

### 4. Report drift back to Strata

Whenever the implementation introduces a component the baseline does not model, or changes a contract, call `report-arch-drift` with:

- `issueKey`: the issue you worked on (links the new node to it)
- `nodeName`: the component name, for example `"FX-Rate-Svc"` or `"CurrencyRate"` (required)
- `layer`: `"BA"` (Business), `"AA"` (Application), `"DA"` (Data), or `"TA"` (Technology)
- `title` and `summary`: what changed and why, including the files or modules involved
- `connectedToNodeId`: the existing node it depends on or serves, for example `"aa-payment-core"`

If `nodeName` matches an existing node, Strata records a contract update instead of a duplicate node. Drift reports never change the baseline on their own: tell the engineer that an architect must approve the proposal in **Jira → project sidebar → Strata 4A Studio → Drift proposals**.
