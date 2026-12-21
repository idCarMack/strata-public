# Judge Testing Guide

**First run · about 15 minutes.** Install Strata in step 1 and load the six sample issues in step 2. Explore 3.1–3.4, jump to 3.8, then follow 4.1–4.7 and step 5. Keep both Epics open through step 5. Save the optional experiments in 3.5–3.7 for after the walkthrough and any MCP check.

**Evaluating MCP?** After step 2, jump straight to [step 11](#11-mcp-for-coding-agents-optional) with the Failover Epic key. You can also [watch the tool calls at 3:24](https://youtu.be/a2RjEXuxNSw?t=204).

**4A** is Strata's architecture model: the four TOGAF architecture domains, Business (BA), Application (AA), Data (DA), and Technology (TA). Node keys such as `AA-01` carry the layer code.

**What you need**

| For | Requirement |
| :--- | :--- |
| Everything | An Atlassian Cloud site with **Jira** (Jira Software), and a site admin to install the app |
| The Confluence macro (step 9) | **Confluence** on the same site (optional) |
| Rovo chat (step 10) and MCP (step 11) | A site with **Rovo enabled**, such as the Codegeist development site from `forge site provision` |
| Teamwork Graph Goals and people | An **organization admin** to approve the `read:graph:*` scopes at install |
| The release gate (step 4) | A **company-managed** Jira project and a **Jira admin** to configure the workflow validator |
| MCP (step 11) | An admin to click **Enable tools** for the app in Atlassian Administration |

The core Jira walkthrough runs on Forge without a separate Strata account or API key. The optional MCP check needs a client and OAuth authorization.

## 1. Install

Review the [Terms of Service](TERMS.md) and [Privacy Policy](PRIVACY.md) before installing or using Strata. Use a dedicated test project with synthetic data.

1. [Open the Strata installation page](https://developer.atlassian.com/console/install/3c846c28-8431-4337-b833-bc58936374f5?signature=AYABeCTAv3%2FakU6gOpaTlmF0imgAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBCiuu2cuIG2HMpoReO6JPhAAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDMcpW8WvHJcvLxwtCAIBEIA7%2FUsFZ272hgwAkk%2BUQNyyFsupBtyorPB9MYmd0hyg7cEJfwCyZ36khYhq3n5jTGavb8XDtuG44H4JjZ0AB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHaUcQs%2FaBN790WxkSSnqsGAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMW3mh5ggA51dA0dyCAgEQgDv2u%2F7R4te0C%2FmtoH4THp7vwLk372Hk5csYO%2BG%2BysKZBJiK4H7ZJBJM3KhD%2BFsqnbgHu0OlsdgPaeotyQAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASzT9OE4sETC5EYzz%2FEcw38AAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAyxBYUSoQLy6BvLHewCARCAO%2BSXtpRx%2BkcCgzwNYHcVC2UFsmlrBmtp%2Brd8uDCcmG%2Bupcf31vMtpJwpj3NunuxNmiJ83l%2BH3q5Qq4G2AgAAAAAMAAAQAAAAAAAAAAAAAAAAADQQDN05YU3fR2HOQBLMTd%2F%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADL8woom1wXt3cy1HzJ%2BM%2BBuqE2B9OfvskB%2FfO%2FG2q5rwEp9H8ecTzu5Pqa81CFsSXD67HvGDOXfTGAXeB%2FlSC5obBo%3D&product=jira&product=confluence) and choose **Get app**. Select your test site.
2. Install on **Jira**. Select **Confluence** as an additional connection on the same site to try the macro in step 9.
3. Approve the requested scopes. The Teamwork Graph scopes (`read:graph:*`) need an **organization admin**. Without them everything else works, and the Teamwork Graph card says it is unavailable.

Use a Jira Software project you can create issues in. A **company-managed** project lets you try the release gate in step 4; team-managed projects work for everything else, and company-managed ones with components give the richest bootstrap. Standard Atlassian trials may not show Rovo chat.

## 2. Create the 4A baseline (1 minute)

1. In your Jira space, open **Strata 4A Studio** from the tabs above the board. In a new space it is not a tab yet: click **+** at the end of the tabs, choose **Apps**, then **Strata 4A Studio**, and **Add to navigation**. When the tabs do not fit, Jira moves some of them under **More**.
2. Choose one:
   - **Load the demo scenario** with **"Also create 6 sample issues"** ticked (recommended for a first look). Two teams ship in the same release: the Global Payments Product team's **"Global Multi-Currency Real-Time Settlement Support"** Epic and the Payments Platform team's **"PSP Rate-Limit Resilience & Payment-Core Failover"** Epic, each with a story, plus two P1 bugs on the Payment-Core service. All six are unassigned and labeled `strata-demo`, and every health signal is computed from them. The Studio opens with **Release readiness** showing the two teams' collision on **OrderLedger**, lit on the map, and a **Start here** strip above the canvas: four steps from that collision to the release gate (three in a team-managed project, which has no gate), each with what to expect, checked off from live Jira data as you go (the gate step once Jira has refused one of the demo Epics). Collapse or close it any time; **Help** (the **?** at the top right) reopens it, says what 4A means, and where Strata shows up in Jira outside the Studio.
   - **Bootstrap from this Jira project** to model your own project from its components, Epics, and recent issues. Step 7 walks through that path.

## 3. Explore the Studio (3 minutes)

On a narrow screen (for example Jira with its sidebar open on a laptop) the toolbar shortens its labels to **Readiness**, **Simulate**, and **Proposals**, and shows the risk filters as icons; hover over one for its name.

1. Click **Payment-Core**: its upstream capabilities and downstream data and infrastructure light up. The red badge shows the 2 open P1 bugs counted from Jira, and the inspector lists their keys as links. **Goals and people** lists the open work on the node, the Atlassian Goals it serves (Teamwork Graph), and who it is assigned to; with no Goals linked on your site, or without the admin-approved Teamwork Graph scopes, it says so.
2. Narrow the canvas: click **P1 bugs**, **Schema guard**, or **Drift** in the toolbar to see only the nodes carrying that badge, or type an owner, table, or contract word (for example `idempotency`) in **Find node, owner, contract** and press Enter to open the first match.
3. Click the dependency between **API Gateway** and **Payment-Core**: its contract opens for editing. Dependencies are first-class: their contracts are what coding agents read before they change either side.
4. Click **Simulate change**, select **PostgreSQL Primary**, then **Run simulation**: the verdict is **CAUTION**, not BLOCKED. Upgrading the database does not need a migration story for the tables on it; it does reach the regulated capability above it. Now select **Payment-Core** instead: BLOCKED, because it has open P1 bugs and writes the schema-guarded ledger. The blast radius has a direction.
5. Click **Add node**, add a Data node, then drag from the bottom handle of an Application node to its top handle to connect them; the new dependency opens so you can write its contract. Drag a node up or down: it snaps back into the lane of its layer.
6. Open **Guardrails**: each rule says what evidence it reads from Jira. Switch one between BLOCKER and WARNING and back. A guardrail can also be turned off; with every guardrail off an Epic reads **100 · CAUTION**, not READY, because nothing was checked.
7. **Optional · leave FX pending for the walkthrough.** In **Drift proposals**, inspect **"Add FX-Rate-Svc & CurrencyRate Entity from IDE Implementation"**. Approving it on v1.0 adds two nodes and three dependencies. If you already approved it, Settlement needs migration stories for both OrderLedger and CurrencyRate in step 4. The video approves a different proposal later, for the new table `psp_failover_log`.
8. **Release readiness** (open after the demo loads, or click it): the panel scores up to 25 of the most recently updated open Epics and lists the worst scores first. Both demo Epics show **40 · BLOCKED** with two blockers and two warnings. Each is reasonable on its own board; the panel lists where they **collide**, schema-guarded nodes first: the resilience Epic adds reconciliation columns to **OrderLedger**, which settlement reads; both change **Payment-Core**, which has open P1 bugs; and both use **OrderMain**. Click **OrderLedger** in the collision list: the map lights the shared table and what each Epic changes, with the Payment-Core edge between them, and tags OrderLedger **Collision**. Click **Show on map** under the resilience Epic: its blast radius lights up, tagged **Blocker** where a blocker guardrail fails and **Collision** where the other Epic touches it too; hovering an Epic or a collision previews it without moving the view. Open **Who to coordinate with** under OrderLedger: it shows the Goals that work serves and the assignees to agree the release order with. Fresh samples are unassigned, so expect the OrderLedger owner. The video uses two assignees and a shared Goal. To reproduce that view with Teamwork Graph access, assign each Epic to a different person, link both to one Goal and refresh Release readiness.

## 4. Take a real Epic from BLOCKED to READY (5 minutes)

1. Open the demo Epic **"Global Multi-Currency Real-Time Settlement Support"** created in step 2 and open the **Strata 4A Governance** panel: the first time, click the apps icon (four small squares) next to the issue title and choose **Strata 4A Governance**; after that the panel stays on the issue.
2. Expect **40 / 100 BLOCKED**, with the arithmetic under the score (`100 − 2 × 22 (blockers) − 2 × 8 (warnings) = 40`). The score card shows the blast radius by role: what the Epic **changes** (the capability and the services that realize it), what those **use directly**, what they **run on**, and what the change **can affect**. Four guardrails are missing evidence:
   - Blocker: Payment-Core has 2 open P1 bugs. The check lists both bug keys; click one to open it.
   - Blocker: the schema-guarded entities the Epic uses (OrderLedger, and CurrencyRate once you approved the drift proposal) have no migration story. Each one needs its own.
   - Warning: Risk & Compliance Audit relies on Payment-Core, which this Epic changes, and no compliance sign-off is tracked.
   - Warning: the change runs on several infrastructure tiers and no cross-tier load test is planned.

   Under the score, **Next step** names the one thing to do first (resolve the two P1 bugs, owned by the Payments Platform Team), and a line says what the verdict rests on: links confirmed in Jira, and when open P1 bugs were last read. The score card takes the verdict's color, so 81 CAUTION is amber, not green.
3. Click **Decompose by architecture boundaries** and review the drafts. Keep them all ticked; you can rewrite any title first (the `strata-` labels stay, so the story still counts). Then click **Create N child issues in Jira**. The stories appear under the Epic with `strata-<node>` labels. A migration story now exists for every schema-guarded entity, so the Data guardrail moves from missing to **planned** and costs half: **51 / 100**. Click **Decompose** again: the drafts are marked **Exists** and cannot be created twice.
4. Move both demo P1 bugs to Done. The trigger refreshes node health and the recorded verdicts; reopen the panel: no blocker is missing any more, **73 / 100 CAUTION**. The same bugs held the second team's Epic back, and it moves to **62**, still **BLOCKED**: its own OrderLedger migration is not planned.
5. Click **Request compliance sign-off** and **Create load-validation story**. If you use Rovo for either action (step 10), skip that button. With both checks planned, expect **81 / 100 CAUTION**. The score rises as you complete the work.
6. Move every issue listed under **Planned** to Done, including each required migration, the compliance sign-off and load validation. Reopen the panel to see **100 / 100 READY**. Click **How it got here** to inspect the evidence behind each change. The main milestones are **40 → 51 → 73 → 81 → 100**. As Jira processes individual updates you may also see 77, 92 or 96. Refresh **Release readiness** once Jira has indexed the changes. READY reflects the configured checks and Jira evidence. It does not verify test execution or deployment.
7. READY for one Epic is not a safe release. Release readiness still lists **"PSP Rate-Limit Resilience & Payment-Core Failover"** at **62 · BLOCKED**, and the OrderLedger collision is still there: the two teams still have to agree which migration goes first. With the release gate below, moving that Epic to Done is refused.
8. READY is not for keeps (optional). Move the OrderLedger migration story back to In Progress: **89 / 100 CAUTION**, a plan again. Move it out of the Epic instead: **78 / 100 BLOCKED**, and the gate refuses the Epic. A new Highest-priority Bug labeled `strata-aa-pay` blocks it too, until the bug is Done. Each time the trigger updates the verdict JQL reads, without anyone opening the Epic, and the Trajectory keeps the setback as a step of its own. Before step 5, put the migration story back under Settlement and move the story to Done. Move any test bug you created to Done as well. Confirm the open Epic is **100 READY** again.

Every guardrail reads its evidence from Jira, and the Guardrails panel in the Studio says what that evidence is. The one-click fixes only create issues; nothing is hidden inside the app.

**Search and gate on the verdict (optional, 2 minutes).** Strata records every score on its issue, so Jira search finds it: try `strataVerdict = BLOCKED`, `strataScore < 60 ORDER BY strataScore`, or `strataOpenBlockers > 0` in a filter or a dashboard. To stop a BLOCKED Epic from being closed, a Jira admin of a company-managed project opens **Space settings > Workflows > Edit workflow** (**Project settings** on sites still on the older navigation), clicks the transition into **Done**, clicks **+** next to **Validate details**, picks **Strata 4A release gate** (it needs no configuration), clicks **Add**, then **Update workflow**. Moving a BLOCKED Epic to Done is then refused with **Transition failed** and Strata's reason: the score, the failed blocker guardrails, and the issues to finish or the action to take (for example "Schema migration for guarded data (Create migration story)"). CAUTION and READY Epics move as before. Once the gate has run in a project, the issue panel says so under the score, with when it last ran: on a BLOCKED issue that transitions using it refuse the issue, on a CAUTION or READY one that it lets the issue through. In the Studio, the **Start here** gate step checks off with "Jira refused `<KEY>`: the gate works." The gate scores the issue live when it runs, and lets the transition through if Strata cannot score it, so it never locks a workflow.

## 5. Add a guardrail of your own (1 minute)

1. In the Studio, open **Guardrails** and click **Add your own guardrail**. Name it "Security review on the edge", evidence "security review", **Watches: Chosen nodes** with **API Gateway** selected (a guardrail can watch several nodes, in any layer), severity Warning.
2. Reopen the settlement Epic: it changes the API Gateway, so it is no longer READY. The new check is missing: **92 / 100 CAUTION**.
3. Click **Create "security review" issue** (**96**, planned), move that issue to Done, and the Epic is READY again.

## 6. Triage a bug (1 minute)

Open one of the demo P1 bugs, for example **"Payment-Core double-posts journal entries when the FX provider times out"**. The panel adds a **Root-cause triage** card: Payment-Core with HIGH confidence, because the bug is linked to it and names it, and the business capabilities at risk. The bug is scored as a fix: it is not blocked by the P1 bugs on its own service, itself included.

Create a bug that names no modeled component (for example "Login button misaligned on mobile"): the card says **No root cause** instead of guessing, and the panel opens the node picker so you can link it.

## 7. Bootstrap your own project (optional, 2 minutes)

This path uses no demo data. It works best in a project that has a few components and Epics; a project without them (such as the sample **Mobile Dev** project on a Codegeist site) gets nodes suggested from its issue summaries instead.

1. In another Jira project, open **Strata 4A Studio** and choose **Bootstrap from this Jira project**. Components become Application, Data, and Technology nodes by name, Epics become Business capabilities, and issues that share components become dependencies. A sub-task counts toward its story's Epic. With no components or recurring labels, Strata suggests Application, Data, and Technology nodes from what at least two issue or Epic summaries talk about (login, the user interface, user accounts, deployments, and so on), each naming the issues it came from, for you to rename or delete; they carry no Jira link, so no bug counts on them until you link one. The notice says what was built, what was left out, and which open P1 bugs are not linked to anything yet.
2. Open any issue of that project that has a **component**. The panel scores it straight away: **Architecture scope** shows the node with "(Jira component)" next to it. No label was added; the component is the link. An Epic is linked to the capability bootstrapped from it the same way.
3. Create a Bug with the highest priority on a component, then open an Epic whose stories use that component: the bug blocks the Epic, whichever layer the component landed in.

## 8. Watch drift detection (1 minute)

Return to the payments demo project if you tried step 7. Create an issue with this summary:

> Payment-Core writes FX quotes to table quote_snapshot

Back in the Studio, **Drift proposals** shows a new proposal adding the `quote_snapshot` data entity, wired to Payment-Core. Saving the issue again does not create a duplicate. Ordinary prose does not trigger it: "see the table below" proposes nothing.

## 9. Confluence macro (optional, 2 minutes)

1. Edit any Confluence page, for example one titled "ADR: OrderLedger settlement currency", and insert **Strata 4A Architecture Slice**: type `/`, choose **View more**, and search for "Strata" (the quick insert list may not show newly installed apps yet). Pick your Jira project, then pick a slice, for example **OrderLedger and everything connected to it**, and publish.
2. The page shows that slice as a live diagram: the node, what it depends on, and what relies on it, with health from Jira. Click a node for its contracts, owner, and dependencies.
3. Above the diagram, **Open work on OrderLedger** lists the open Epics on it, live from Jira: after the demo load, the Payments Platform Epic **changes it** and the settlement Epic **uses it directly**, each with its Ship Confidence, and the **Collision on OrderLedger (schema-guarded)** says the two teams have to agree the order. It reads as you, so it shows only the Epics you can see in Jira.
4. Back in Jira, open the settlement Epic: under its blast radius, **Documented in** links to the page, because the page's macro focuses on OrderLedger, which the Epic uses. Every issue that changes or uses OrderLedger links to it the same way; remove the macro or delete the page and the link goes away.
5. Edit the page and add a sentence such as "We will add LedgerArchiveWorker to archive old entries." After publishing, a drift proposal from that page appears in the Studio.

## 10. Rovo agent (optional, 3 minutes)

Open Rovo chat, choose **Strata 4A Architect** (click **Change agent** and search for "Strata"; Rovo lists only its own agents first), and ask:

- "Can `<EPIC-KEY>` ship?"
- "What would it take to make `<EPIC-KEY>` READY?"
- During step 4.5, try "Create the load validation story for `<EPIC-KEY>`." Review and confirm the action. The check becomes planned. Finish the story and the other outstanding checks before expecting READY.
- "Decompose `<EPIC-KEY>` by 4A boundaries."
- "Triage `<BUG-KEY>`."
- "Before I open a pull request for `<EPIC-KEY>`, check my change: it touches the table order_ledger.fx_rate and the API POST /v3/payments/settle, and adds the dependency Payment-Core -> Redis Cluster." Use the **Settlement** Epic here. The agent calls `check-code-change` and identifies the contracts, the OrderLedger schema guard and the missing direct dependency. Redis Cluster starts outside Settlement’s scope. Approving FX brings it into scope through CurrencyRate, but leaves the direct dependency unmodeled.
- On an issue that Strata reports as UNMAPPED (for example a bug "Card declined twice"), click **Ask Rovo to map it** in the issue panel. It opens Rovo chat with Strata 4A Architect and the question already typed in. Strata's engine only matches words; the agent reads the architecture, proposes Payment-Core with its reasons, and links the issue with `link-issue-to-4a` after you agree. Click **Refresh score** in the panel to see the new verdict. The same button sits next to **Confirm suggested links** when the scope is only a text match.

The agent answers only from action results, explains the score with its arithmetic, and asks before creating or linking anything. The same agent can run inside a Jira Automation rule (**Use Rovo agent** action), for example to comment the verdict when an Epic moves to a release status.

## 11. MCP for coding agents (optional)

**Setup · allow about 10 minutes.** Use the Rovo-enabled site where you loaded the six sample issues in step 2. You need an admin to enable tools and an MCP client such as Claude Code. If the tool list fails, see item 3. Without admin access, [watch the MCP check and Studio review](https://youtu.be/a2RjEXuxNSw?t=204).

1. In [Atlassian Administration](https://admin.atlassian.com), open **Apps → Sites → your site → Connected apps**, choose **strata**, and on **Details** under **Tools** click **Enable tools**. It should read "Expose tools to MCP-compatible apps: Enabled".
2. Add the server to the agent. For Claude Code:
   ```bash
   claude mcp add --transport http strata https://mcp.atlassian.com/forge/3c846c28-8431-4337-b833-bc58936374f5
   ```
   Then run `/mcp`, authenticate, and pick the site where Strata is installed. The eight Strata 4A MCP tools are listed. Other MCP clients use the same URL over HTTP with OAuth.
3. If listing the tools fails with "not allowed to expose its tools over the external MCP endpoint", see the workaround reported for apps connected to both Jira and Confluence ([Atlassian Developer Community thread](https://community.developer.atlassian.com/t/rovo-mcp-external-endpoint-returns-not-allowed-to-expose-its-tools-when-enable-tools-is-turned-on-while-the-app-is-connected-to-jira-confluence/103670)). On a dedicated test site, the admin can try **Disable tools → Enable tools** and retry. If needed, the admin can temporarily disconnect Confluence under **Manage connections**, enable tools and reconnect Confluence. Avoid interrupting a shared site.

**Read-only check · about 2 minutes after setup.** Use the original payments demo (v1.0). Replace `<FAILOVER-KEY>` with the Jira key of **PSP Rate-Limit Resilience & Payment-Core Failover**. Run this prompt on its own before using the full skill.

```text
Use only the two Strata MCP tools below. Pass issueKey "<FAILOVER-KEY>" to both.
1. Call get-4a-context and show the issue scope.
2. Call check-code-change with the same issueKey and these inputs:
   apis: POST /v3/payments/settle
   tables: order_ledger.recon_batch_id, psp_failover_log
   dependencies: Payment-Core -> Redis Cluster
Show the returned verdict and findings, then stop.
Do not edit files, change Jira issues, link nodes or submit drift proposals.
```

**Expected on v1.0.** Look for `verdict: NEEDS_REVIEW`. OrderLedger is schema-guarded. The map lacks both the `psp_failover_log` table and the direct Payment-Core → Redis Cluster dependency. Redis stays outside the scope of **Failover** even if you approved FX. The FX proposal extends the scope of **Settlement** (step 10).

**Optional · submit a proposal after the walkthrough.** To try a proposal, explicitly authorize `report-arch-drift` for the new table's `driftDraft` only. A first submission returns `RECORDED`. Check **Drift proposals** in Studio. The proposal stays pending until reviewed, and only approval adds the table to the baseline.

**Full coding workflow (optional).** Add [`skill.md`](skill.md) to the agent, and ask it to implement an issue. On any issue, the Strata panel's **Copy MCP prompt for your IDE** copies a prompt with the issue key and the same four steps. It calls `get-4a-context` with the issue key before coding and gets the issue's whole blast radius: the nodes it changes, what they depend on, and their contracts, each tagged with its role. Before it opens a pull request it calls `check-code-change` with the APIs, tables, and dependencies its diff touches, and gets back what to fix and a ready-made drift payload for anything new. It calls `report-arch-drift` afterwards; the proposal shows up in the Studio. Repeating the same report returns `ALREADY_QUEUED` while pending or `ALREADY_REVIEWED` after review.

## Cleanup

- In the test project, use `project = YOURKEY AND labels = strata-demo` with your project key. Review the results and remove only issues created for your test. Check any additional issues you created separately.
- In a disposable test project only, **Workspace → Clear baseline** in Studio removes the architecture and drift queue. It leaves Jira issues in place.
