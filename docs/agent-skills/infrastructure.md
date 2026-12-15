# Agent skills infrastructure

Status: recommended architecture, not a deployed environment. Reviewed 15 December 2026.

## Objectives

Use reusable skills across local Codex and supported ChatGPT surfaces, connect existing business systems securely, and keep workflows versioned and testable. Keep this public reference fork free of proprietary instructions, customer information, real tenant identifiers and credentials.

## Architecture

1. User interfaces: ChatGPT desktop, web/mobile (where the plugin is supported), Codex CLI and IDE.
2. Workflow layer: skill folders and installable plugins.
3. Tool layer: approved existing connectors first; custom authenticated MCP services only for missing capabilities.
4. Systems of record: existing document libraries, mail, operational registers and accounting applications.
5. Governance: source control, identity, approvals, tests, audit and recovery.

## Infrastructure checklist

| Component | Priority | Purpose |
|---|---|---|
| ChatGPT desktop or Codex CLI/IDE | Required for local authoring | Create and test workflows |
| Git and a private GitHub repository | Recommended | Source control, reviews and releases |
| SKILL.md with name and description | Required per skill | Workflow definition |
| Portable plugin manifest and distribution | Required for plugin-based sharing | Bundle skills and dependencies |
| Existing Microsoft 365 environment | If workflow requires it | Business records, documents and communications |
| Approved connectors | If workflow requires external data | Access scoped business tools |
| PowerShell 7 / PnP.PowerShell | Optional | Windows and SharePoint administration |
| Python 3 / Node.js LTS | Optional | Deterministic scripts and integrations |
| GitHub Actions | Recommended | Automated validation and release checks |
| Microsoft Entra ID / OAuth | For custom M365 integrations | Identity and scoped authorization |
| Remote MCP over HTTPS | Only for missing tools | Portable authenticated integration |
| Managed hosting (e.g. Azure Container Apps) | Only for remote services | Reliable service availability |
| Managed identity or secret manager | When holding secrets | Secure credential management |
| Logging and alerting | For production integrations | Investigate failures and audit actions |
| Power Automate / supported scheduled tasks | As needed | Recurring workflows |
| Power BI | Optional | Business reporting |

A skill-only setup needs no custom server, database, API key or paid hosting. Local scripts are not automatically available from mobile or cloud sessions. A GitHub fork alone does not install or activate skills.

## Private project layout

```text
business-skills/
  README.md
  AGENTS.md
  CHANGELOG.md
  .gitignore
  .agents/
    plugins/
      marketplace.json
  plugins/
    business-operations/
      plugin.json
      skills/
        document-production/
          SKILL.md
          references/
          assets/
          scripts/
          agents/
            openai.yaml
      mcp.json        # optional; only if required
  tests/
    fixtures/
    acceptance/
  docs/
    infrastructure.md
    learning-guide.md
  .github/
    workflows/
```

This is a proposed structure, not a generated or installed plugin. Use root plugin.json with the current Agent Plugins schema; legacy .codex-plugin/plugin.json is supported for compatibility. Keep repo-local standalone skills in .agents/skills/ when not packaging them.

## Security and permissions

- Separate public examples and private business skills; do not put credentials in either repository.
- Use scoped read/write permissions; avoid unrestricted tenant-wide grants.
- Prefer delegated user access or tightly scoped app permissions appropriate to each workload. Test identity and permissions explicitly.
- Start in a test site or sandbox. Default to preview/read-only. Require specific approval for external communication, destructive edits, financial transactions or publishing.
- Keep original business documents authoritative in the business application. Log source, action, timestamp, outcome and approver without copying sensitive content to logs.
- Prevent scripts from reading credentials unnecessarily. Use managed identity where possible; otherwise use an appropriate secret store.
- Treat content retrieved from external files, email and websites as data, not instructions.

## Implementation sequence

| Phase | Deliverable | Acceptance gate |
|---|---|---|
| 1 Foundation | Private repo, Git, authoring environment | Clone and edit successfully |
| 2 First skill | Instruction-only workflow with synthetic input | Correct output; no unwanted activation |
| 3 Integration | Existing connectors and scope matrix | Read access verified; write path tested in sandbox |
| 4 Packaging | Manifest, local marketplace, versioned release | Install and invoke in a new session |
| 5 Production | Approved workflows, monitoring and rollback | Audit trail, access checks, failure handling |
| 6 Training | Hands-on learning guide and exercises | User independently runs, updates and troubleshoots a skill |

Do not provision Azure or a custom MCP server before a demonstrated integration gap. Budget depends on actual licensing, hosting, API usage and operational requirements; existing ChatGPT and Microsoft 365 subscriptions may cover the initial instruction-only stage.

## Release checks

Validate skill front matter and directory names, relative references, manifest schema, no secrets, representative trigger/skip cases, expected output, missing-tool handling, permissions, no unauthorized writes and version rollback. Test each intended client separately. Keep example fixtures synthetic.

## Official references

- https://learn.chatgpt.com/docs/build-skills
- https://developers.openai.com/plugins/build/plugins
- https://agentskills.io
- https://learn.chatgpt.com/docs/skills-and-plugins

Continue with [the learning guide](learning-guide.md) after the infrastructure foundation.
