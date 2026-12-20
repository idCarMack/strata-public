# Strata Privacy Policy

**Codegeist 2026 evaluation edition · Last updated 20 December 2026**

Strata Labs is the project team that provides Strata, an independent app built on Atlassian Forge. We are responsible for the privacy, security and integrity of the end-user data we or Strata process. Atlassian runs the underlying platform. Direct questions or requests to Strata Labs using the **Customer support contact** on Strata’s installation page. If you installed through your organization, your site administrator can help you reach us.

## What Strata does with data

Strata helps teams map architecture, identify dependencies and assess release readiness. Use a test site with synthetic work items for evaluation. Avoid secrets, credentials, sensitive personal information and confidential production data.

| Feature | Data used and why |
| --- | --- |
| Jira and architecture maps | Strata reads project and component details, including component lead display names when supplied, work item IDs, keys, summaries, descriptions, labels, priorities, relationships, statuses and resolutions. It uses these to build and maintain maps, check rules and identify work affected by a change. |
| Ownership and coordination | Strata looks up Jira assignees, account IDs, display names, related work and linked goals when you request coordination details. It uses these results to show whom to contact. The list of people returned by this lookup is not saved as a directory in Forge storage. |
| Confluence | For connected pages, Strata uses page and macro identifiers, titles and published page content to show architecture views and suggest updates. Suggested changes can retain titles, references and extracted component names. |
| Rovo and coding tools | When used, these tools process the inputs you or your agent supply, such as issue keys, change descriptions, API paths and table names. They can return project context, evaluate changes or write requested updates. |
| Support and diagnostics | Support correspondence can include your contact details and the material you choose to send. Diagnostic logs may include issue keys, project or page identifiers, operational events and error details. We use these to answer requests and troubleshoot problems. |

## How a name can be saved and reused

When you choose **Bootstrap from this Jira project**, Strata can copy a component lead’s Jira display name into the **Owner** field and use it to form the **Owner team** label. The baseline stores this text without the lead’s account ID. It has no automatic expiry and can retain a name for more than 24 hours. A Jira profile change does not automatically correct this copy.

The owner and team can appear in Studio, connected Confluence views and tool results. When you create child issues from a breakdown, their Jira descriptions or acceptance criteria can include the team label and therefore the lead’s name. People can also supply names in editable fields, issue summaries, contracts, page titles or proposals. For evaluation, use a test project with synthetic data and fictional names.

## What is saved

- **Atlassian-hosted Forge storage** holds project maps, owner and team fields, rules, dependencies, project and page references, suggested changes and work item identifiers. Release gate records include the last run time and can include the last refused issue key and time.
- **Jira** stores work items and labels created or changed through Strata. Strata also records verdicts, scores and their recent history in issue properties. Project events can refresh these records in the background.
- **Your browser** may keep progress and display preferences for the Start here guide, keyed to the project and sample Epic. Clearing the relevant site data removes those local preferences.

## Who can receive data

Strata uses Atlassian services, including Forge, Jira and, when enabled, Confluence, Teamwork Graph and Rovo. Some operations use the current user’s permissions. Background tasks and some agent actions use the app’s permissions. Shared maps, proposals, reports and work items can show other site users information derived from source records. Choose a workspace and audience appropriate for the data you use.

If an administrator enables external MCP tools and a user authorizes a client, that client may receive tool results including architecture details, owner names, work item information and recommendations. Its provider may process and retain these under its own policies. Check the client’s settings and policies before connecting it. You can evaluate the core Jira features without an external client.

We do not sell end-user data or use it for advertising. We may disclose information when required by law.

## Where data is stored and for how long

Forge-hosted persistent data follows the location of the host Atlassian app for data covered by its residency settings. Depending on the installation, supported locations include Australia, Canada, Germany, Ireland, India, Japan, Singapore, South Korea, Switzerland, the United Kingdom and the United States. Global settings allow Atlassian to move data between supported locations. Processing, logs and account services may operate elsewhere. Ask your site administrator about your site’s location. See [Forge data residency](https://developer.atlassian.com/platform/forge/data-residency/) and [Atlassian’s hosting locations](https://support.atlassian.com/security-and-access-policies/docs/understand-data-residency/).

Project records may remain while the app is installed until updated, replaced or removed. To correct a copied name, update both **Owner** and **Owner team** in Studio. Check any Jira issues already created from that map separately. Editing a node leaves those issues unchanged.

**Clear baseline** removes the project’s active map, proposal list and last gate run time from the app. It can leave other records, such as page bindings, issue references and the last gate refusal. It does not delete Jira issues, issue properties or Confluence pages.

**Uninstalling Strata** starts Atlassian’s [Forge storage retention and recovery process](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/). Atlassian currently retains recoverable Forge storage for 28 days after uninstall. Deleted data and backups follow Atlassian’s disposal schedule. Jira records, Confluence content, platform logs and external client copies have separate retention controls.

## Your choices and requests

Contact your site administrator about project access, connected tools and corrections to source records. To request access, correction or deletion of personal data held by Strata, contact Strata Labs through the installation support contact. Identify the relevant site and project and describe the request. Do not send passwords or access tokens. We may need to verify the request and work with your administrator or Atlassian. Applicable rights depend on your location.

We will publish updates here and notify users and Atlassian of material changes. See also the [Strata Terms of Service](TERMS.md).
