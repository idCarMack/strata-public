# Strata

> **A living architecture map that scores every Jira change before it ships.**
> A Forge app for Jira, Confluence, and Rovo, built for **Atlassian Codegeist 2026** ("Build with context. Ship with confidence.").

This repository holds Strata's public material: the [judge testing guide](JUDGE_TESTING_GUIDE.md) and the open-source [`skill.md`](skill.md) for coding agents. The app's source code is private.

- [Install Strata on Atlassian Cloud](https://developer.atlassian.com/console/install/3c846c28-8431-4337-b833-bc58936374f5?signature=AYABeCTAv3%2FakU6gOpaTlmF0imgAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBCiuu2cuIG2HMpoReO6JPhAAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDMcpW8WvHJcvLxwtCAIBEIA7%2FUsFZ272hgwAkk%2BUQNyyFsupBtyorPB9MYmd0hyg7cEJfwCyZ36khYhq3n5jTGavb8XDtuG44H4JjZ0AB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHaUcQs%2FaBN790WxkSSnqsGAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMW3mh5ggA51dA0dyCAgEQgDv2u%2F7R4te0C%2FmtoH4THp7vwLk372Hk5csYO%2BG%2BysKZBJiK4H7ZJBJM3KhD%2BFsqnbgHu0OlsdgPaeotyQAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASzT9OE4sETC5EYzz%2FEcw38AAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAyxBYUSoQLy6BvLHewCARCAO%2BSXtpRx%2BkcCgzwNYHcVC2UFsmlrBmtp%2Brd8uDCcmG%2Bupcf31vMtpJwpj3NunuxNmiJ83l%2BH3q5Qq4G2AgAAAAAMAAAQAAAAAAAAAAAAAAAAADQQDN05YU3fR2HOQBLMTd%2F%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADL8woom1wXt3cy1HzJ%2BM%2BBuqE2B9OfvskB%2FfO%2FG2q5rwEp9H8ecTzu5Pqa81CFsSXD67HvGDOXfTGAXeB%2FlSC5obBo%3D&product=jira&product=confluence)
- [Privacy Policy](PRIVACY.md) · [Terms of Service](TERMS.md)
- **Watch**: [the 4:48 demo video](https://youtu.be/a2RjEXuxNSw), one release from "can this ship?" to Jira refusing an Epic that is not ready
- [Follow the judge guide](JUDGE_TESTING_GUIDE.md) to take Settlement from **40 BLOCKED** to **100 READY** and see why Failover stays **62 BLOCKED** on the same ledger.
- [Check a proposed code change over MCP](JUDGE_TESTING_GUIDE.md#11-mcp-for-coding-agents-optional) in about two minutes after setup, or [watch the recorded check](https://youtu.be/a2RjEXuxNSw?t=204).

## The problem

Software teams track work in Jira as flat issues and keep architecture in Confluence diagrams that go stale within weeks. Nobody can answer "what does this Epic actually touch, and is it safe to ship?" without asking the one architect who remembers.

## What Strata does

Strata keeps a **4A architecture** next to the work: **B**usiness capabilities, **A**pplication services, **D**ata entities, and **T**echnology infrastructure (the four TOGAF architecture domains). It bootstraps that model from the Jira project itself, keeps it healthy with live Jira signals, scores every issue against it, and lets people, the Rovo agent, and external coding agents keep it current.

| Surface | Forge module | What a user gets |
| :--- | :--- | :--- |
| **4A Studio** | `jira:projectPage` | Bootstrap the architecture from Jira components, Epics, and issue history; edit nodes, dependencies, and contracts on a 4-lane canvas; simulate a change; tune guardrails and add your own; approve drift proposals; and see **release readiness**: up to 25 of the most recently updated open Epics, worst score first, and the nodes several Epics change at once. |
| **Governance panel** | `jira:issuePanel` | For any issue: its architecture scope, a directional blast radius, the **Ship Confidence Score (0-100)** with READY, CAUTION, BLOCKED, or UNMAPPED, the arithmetic behind it, its trajectory, every guardrail as missing, planned, or passed with its evidence in Jira, one-click fixes, bug triage, and Teamwork Graph Goals and people. |
| **Architecture slice** | Confluence `macro` | A live slice inside PRDs and ADRs, with the open Epics changing it and their collisions; Jira issues link back to the page. |
| **Strata 4A Architect** | `rovo:agent`, `rovo:skill`, 8 `action`s | Ask in Rovo whether an Epic can ship and what it takes, create missing evidence, link an unmapped issue, decompose an Epic, triage a bug, check a code change, or record drift. |
| **Strata 4A MCP** | `rovo:mcp` + [`skill.md`](skill.md) | The same eight tools for Claude Code, Cursor, and other agents: pull the contracts before coding, check the diff before the pull request, report new components after. |
| **Release gate and JQL** | `jira:workflowValidator`, `jira:entityProperty` | `strataVerdict = BLOCKED` or `strataScore < 60` in any filter; a workflow validator that refuses to close a BLOCKED issue and says what to fix. |
| **Drift guard** | Jira and Confluence `trigger`s | Issue and page updates that mention components the baseline does not model become proposals an architect approves. |

## How a change is scored

1. **Scope**: the nodes the issue is linked to, through `strata-<nodeId>` labels or the Jira components and Epics the nodes were built from. Unlinked issues get suggestions; if nothing matches, the verdict is UNMAPPED instead of a guess.
2. **Blast radius, with direction**: each impacted node is **changed**, a **direct** or **indirect dependency**, or a **dependent** that can break.
3. **Guardrails**: open P1 bugs and schema migration (blockers), compliance sign-off and load validation (warnings), and your own. Each governs only the roles it is about.
4. **Evidence has three states**: missing, planned (the child issue exists but is not Done), and passed (it is Done). A ticket is a plan, not proof.
5. **Score**: 100 minus 22 per missing blocker and 8 per missing warning; planned evidence costs half. READY reflects the configured checks and available Jira evidence. It does not verify that a test ran or a deployment succeeded.

Scores and verdicts come from deterministic rules over live Jira data, never from a language model's guess. Strata runs entirely on Forge: no external backend, no egress, no API keys.

## What's next

- **A baseline that keeps itself true**: drift proposals that retire, rename, and merge nodes as well as add them; structure read from pull requests, deployments, and Compass rather than from what people write; proposals routed to each node's owner instead of one architect; and a baseline that has gone unconfirmed counted as a caveat, so stale architecture can never read as READY.
- **Execution evidence**: CI/CD runs and deployments as guardrail evidence. A failed run can withhold READY; a green run alone never gives READY.
- **Organization-wide architecture**: one architecture across Jira projects, reusing the Compass component catalog instead of duplicating it.
- **Adaptive governance**: role lenses (architect, release manager, developer) on one verdict, and versioned governance policies instead of ad hoc score weights.

## License

[`skill.md`](skill.md) and the documentation in this repository are available under the [MIT License](LICENSE).
