# Capability register and continuity plan

Purpose: capture useful capabilities, infrastructure, examples, future improvements and outstanding decisions in durable project records. This is a public-safe reference inventory, not a list of verified installations. Keep business-specific requirements, private links, customer data and operating instructions in the private implementation repository.

## Working rule

Capture every identified useful capability. Prioritize rather than discard. Deferred items must retain a reason, dependency, owner or role, and a next review point. Never silently remove a requirement or mark an untested feature complete. Revisit this register at each release and before handover. Discover new capabilities by reviewing current official documentation, actual connected-tool inventories and user feedback. Record the source and date; do not assume an integration is available simply because it exists in documentation.

## Initial capability inventory

Status: all items below are candidates or documented foundations unless explicitly verified separately. Priorities: P0 foundation, P1 initial operational value, P2 expansion, P3 optional exploration.

| ID | Capability | Priority | Validation or next action |
|---|---|---|---|
| F01 | Private source repository and public reference separation | P0 | Create private repo; verify visibility and access |
| F02 | Git, branches, pull requests, releases, rollback | P0 | Test clone, review and restore |
| F03 | ChatGPT desktop, Codex CLI and IDE | P0 | Verify installation and sign-in on intended devices |
| F04 | Skill discovery, explicit and implicit invocation | P0 | Test trigger and skip prompts |
| F05 | Skill creator and installer | P0 | Author and install synthetic example |
| F06 | Skill instructions, references, assets, scripts and UI metadata | P0 | Validate paths, schema and portability |
| F07 | Private plugin packaging and distribution | P0 | Verify manifest, installation and permitted clients |
| F08 | Existing curated skills and plugin examples | P1 | Inventory and evaluate upstream candidates; preserve license and provenance |
| F09 | GitHub Actions and regression tests | P1 | Test metadata, syntax, sample outputs and secret scanning |
| F10 | Windows PowerShell, Python and Node runtimes | P1 | Install only required dependencies; record versions |
| I01 | SharePoint and document libraries | P1 | Inventory approved operations and scopes |
| I02 | Email search, attachments and draft preparation | P1 | Verify read and draft-only workflows |
| I03 | OneDrive and local file workflows | P1 | Verify authorized access and sync limitations |
| I04 | Existing registers and lists | P1 | Test read, preview, approved update and deduplication |
| I05 | Office documents, PDFs, spreadsheets and presentations | P1 | Test real output artifacts and layout quality |
| I06 | Power Automate and recurring tasks | P1 | Verify schedule, run history and failure alerts |
| I07 | Web research and external portals | P1 | Verify sources, access conditions and reliable retrieval |
| I08 | Custom MCP tools and APIs | P2 | Document gaps in existing connectors before building |
| I09 | Remote desktop or browser interaction | P2 | Verify approved machine, session and operation limits |
| I10 | Accounting, finance and reporting connectors | P2 | Read-only evaluation; approval boundaries |
| I11 | Power Apps and Power BI | P2 | Evaluate integration and dashboard requirements |
| I12 | Mobile access and cross-device continuity | P1 | Verify installed plugin and tool support per client |
| I13 | Structured data extraction and OCR | P2 | Evaluate quality on synthetic documents |
| I14 | Voice, translation and image workflows | P3 | Evaluate actual client support and use cases |
| B01 | Opportunity research and monitoring | P1 | Validate source traceability and duplicate prevention |
| B02 | Estimating and calculations | P1 | Test units, assumptions, rates and independent checks |
| B03 | Professional document and submission production | P1 | Test templates and issue-readiness checks |
| B04 | Document control and quality assurance | P1 | Test naming, revisions, approvals and original preservation |
| B05 | Project continuity and handovers | P0 | Verify fresh-session resumption from project records |
| B06 | Operational administration and asset management | P2 | Define workflows and acceptance tests |
| B07 | Training, exercises and competency tracking | P1 | Complete learning guide and practical assessment |
| B08 | Reporting, analysis and dashboards | P2 | Verify measures, source data and refresh |
| G01 | Identity, least privilege and approval gates | P0 | Test scoped access and restricted actions |
| G02 | Secrets, privacy and data classification | P0 | Review storage, logs and public repo exposure |
| G03 | Audit logs and action verification | P0 | Verify read-back, actor and result |
| G04 | Error handling, retries and duplicate prevention | P1 | Exercise failure scenarios and recovery |
| G05 | Backup, export, version history and recovery | P1 | Perform restore exercise |
| G06 | Hosting, health monitoring and cost controls | P2 | Only provision services for demonstrated needs |
| G07 | Maintenance, compatibility and dependency review | P1 | Record version changes and upgrade tests |
| G08 | User feedback and improvements | P1 | Keep a prioritized feedback queue |

## Required private implementation records

Maintain these as version-controlled Markdown documents (or equivalent issue tracking) in the private repository:

- PROJECT-STATE.md: objective, current phase, verified achievements, blockers and exact next action.
- CAPABILITY-REGISTER.md: this inventory extended with private requirements, owner, source, status, dependencies and acceptance evidence.
- DECISIONS.md: dated decisions, alternatives, rationale and consequences.
- BACKLOG.md: new ideas, defects, deferred tasks, dependencies and priority.
- ENVIRONMENT.md: non-secret environment inventory, versions, account roles and approved integration references.
- TEST-REGISTER.md: cases, expected and actual results, date, version, evidence and open failures.
- CHANGELOG.md: changes by release.
- HANDOVER.md: concise restart instructions, pointers to canonical records, latest verified state and unresolved tasks.
- AGENTS.md: repository instructions requiring agents to read relevant records before work and update them before declaring completion.

Use links to canonical records rather than duplicate sensitive business data. Never store passwords, tokens or private keys in these files.

## Session start and finish protocol

Start: read project state, latest handover, decisions and relevant backlog; verify current repository and environment; identify the next task; check existing assets before creating duplicates. If records or permissions are missing, state the gap rather than guessing.

Finish: record actual changes and evidence, tests run and not run, new discoveries, decisions, blockers, deferred work, and exact next action. Update the capability register where needed. Keep changes in version control and review the diff. Do not rely solely on chat history or model memory.

## Status vocabulary

Candidate; scoped; planned; in progress; implemented (not yet verified); verified; blocked; deferred; retired (reason required). A feature is verified only when it has acceptance evidence in its intended environment.

## Final training and handover gate

Training remains the final implementation phase, with learning materials maintained throughout. Teach the user how to discover, invoke, build, install, test, troubleshoot, update, recover and safely extend capabilities. Demonstrate both routine work and failure recovery. Reconcile every register entry before handover: verified, explicitly deferred with a reason, or blocked with a next action. Review the [infrastructure guide](infrastructure.md) and [learning guide](learning-guide.md).

This inventory is a starting point, not a claim of exhaustive coverage or an automated monitoring service.
