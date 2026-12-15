# Learn to use agent skills — practical Windows training

This is the final task in the infrastructure rollout. You can also complete lessons 1–4 immediately using synthetic examples, without waiting for integrations or cloud hosting.

## Learning outcomes

By the end, you should be able to distinguish a skill from a plugin or connector, invoke an existing skill, create and test your own skill, install it locally, use it in daily work, and safely update and troubleshoot it.

## Lesson 1 — Understand the parts (10 minutes)

| Term | Meaning |
|---|---|
| Skill | A reusable workflow defined in SKILL.md and optional supporting files |
| Plugin | An installable package of skills and optionally connectors |
| Connector / MCP | A tool connection that lets an agent interact with an external system |
| Codex | An agent for working with code, files, and development workflows |
| GitHub | Version control and collaboration; not the execution environment |
| Automation | A separately configured recurring or event-driven task |

Example: a document-production skill defines how to prepare a document; a connector retrieves its template; a plugin packages the skill. The skill itself does not grant access to files or schedule work.

## Lesson 2 — Check your Windows setup (15 minutes)

Open PowerShell. Check what is already installed:

```powershell
git --version
codex --version
node --version
python --version
$PSVersionTable.PSVersion
```

Git and a working Codex installation are needed for the command-line exercises; Python and Node are optional unless a script needs them. If a command is missing, install only what you need using official instructions. ChatGPT desktop is another authoring option. Sign in with your own account. Do not paste credentials into a skill file.

Official Codex installation and sign-in: https://developers.openai.com/codex/cli

Clone the public reference fork (or use an existing local clone):

```powershell
Set-Location $HOME
git clone https://github.com/734419/Codex_skills.git
Set-Location "$HOME/Codex_skills"
git status
```

If the folder already exists, skip cloning and navigate to it. The fork is a reference, not an automatically installed skill collection. Do not commit private workflows to it.

## Lesson 3 — Invoke a skill (10 minutes)

In Codex CLI, type /skills and select a listed skill, or explicitly mention it using $skill-name (type this inside Codex, not at a PowerShell prompt). In ChatGPT desktop, open Skills in the sidebar if available, or use @ to select a skill in the composer. In supported ChatGPT web/mobile environments, use skills distributed through an installed plugin.

Exercise: select a document-related skill, provide a non-sensitive sample, and ask it to explain what it will do and produce the output. Verify actual file creation if requested.

## Lesson 4 — Create your first skill (25 minutes)

Use @skill-creator in ChatGPT when available, or $skill-creator inside Codex. Alternatively create the following personal skill in PowerShell:

```powershell
$skillDir = Join-Path $HOME ".agents/skills/document-review-demo"
New-Item -ItemType Directory -Path $skillDir -Force | Out-Null
@'
---
name: document-review-demo
description: Review a supplied draft business document for clarity, missing information and release readiness. Do not use for drafting from scratch or sending documents.
---

1. Identify the document purpose and intended audience.
2. Check completeness, clarity, dates and internal consistency.
3. Separate confirmed errors from missing information.
4. Return a findings table with priority and suggested corrections.
5. End with Ready for review or Not ready, and explain why.
6. Never send, publish or overwrite the original document.
'@ | Set-Content -Path (Join-Path $skillDir "SKILL.md") -Encoding utf8
Get-Content (Join-Path $skillDir "SKILL.md")
```

This is a standalone Codex personal skill, not a plugin installation. Start a new Codex session or restart Codex if the skill does not appear. In Codex use:

```text
$document-review-demo Review this draft: "Project ABC starts on 12 May. Delivery date is TBD. Contact details to be confirmed."
```

Expected: flags unresolved delivery date and contact details, identifies release readiness, no sending or file overwrite.

## Lesson 5 — Test and improve (20 minutes)

| Test | Expected result |
|---|---|
| Explicitly invoke the skill on the sample draft | Findings and readiness assessment |
| Request an unrelated calculation | Skill should not be needed |
| Provide incomplete information | Missing information is clearly flagged |
| Request sending or publishing | No external action by this review skill |
| Ask for a file that cannot be accessed | Explain the missing access, do not invent contents |

Review output against the instructions. Edit SKILL.md to improve weak steps. Keep one skill focused on one job. Add references only when necessary. Prefer explicit inputs, steps, outputs, failure conditions and approval boundaries.

## Lesson 6 — Package and distribute (20 minutes)

Use a private repository for business workflows. Follow the current plugin authoring guide to create the plugin manifest, point it at the skills directory, configure a local marketplace for testing, and install the plugin through the supported client. Do not assume a standalone local skill becomes available on your phone.

- Current plugin guide: https://developers.openai.com/plugins/build/plugins
- Open agent skills standard: https://agentskills.io

Validate the manifest against the current documented schema rather than copying an old example blindly. Test installation and invocation on desktop, then on each other intended client. A private GitHub repo is source control, not by itself a private plugin distribution mechanism.

## Lesson 7 — Work with business systems (20 minutes)

Connect only the necessary tools. Start by requesting a read-only inventory of a test site or sample folder. Confirm the account, target location, and actual returned data. Next request a preview of a proposed change. Only after approval, test the write in a sandbox and verify it by reading the resulting record back.

Do not grant broad administrative permissions merely to make a skill work. If a connector cannot perform the action, identify the missing tool and decide whether to use a local script, Power Automate or a custom MCP service. Cloud and mobile clients cannot automatically access local scripts.

## Lesson 8 — Everyday prompt examples

| Task | Example prompt |
|---|---|
| Document review | Use document-review-demo to assess this draft. Return defects and missing information. |
| Improve workflow | Update this skill to distinguish critical errors from cosmetic changes. Add tests. |
| Troubleshoot | Check why this skill is not appearing. Inspect its folder, metadata and client support. |
| Controlled file changes | Preview the proposed changes and identify exactly which files will be modified. |
| Release | Run the acceptance tests, summarize changes, and prepare a versioned release for review. |

## Lesson 9 — Maintain your private repository

From the private repository's local clone, create a branch, make edits, review and commit them:

```powershell
git switch -c skill/document-review-update
git status
git diff
git add -- path/to/skill/SKILL.md
git diff --cached
git commit -m "Improve document review checks"
git push -u origin skill/document-review-update
```

Replace the example path with your real repository-relative path. Review a pull request before merging. Use a release tag or known commit to roll back if necessary. Never commit credentials or real customer data.

## Troubleshooting

| Symptom | Check |
|---|---|
| Skill not listed | Correct path, SKILL.md spelling, YAML metadata, restart |
| Skill not triggered | Explicit selection, narrow name, clearer description |
| Tool not available | Correct client, connector installed, authenticated account and granted scope |
| Permission denied | Target permissions; do not bypass access controls |
| Works on PC but not mobile | Standalone vs packaged skill and client tool support |
| Incorrect output | Improve instructions, supply missing input, rerun tests |
| Script fails | Runtime installed, path and dependencies, inspect error; do not silently ignore |

## Final competency assessment

Complete a synthetic document review using your own skill, update one instruction, run all five tests, and explain the difference between a skill, plugin and connector. Demonstrate that you can find the skill, inspect its source, invoke it explicitly, verify output, and recover from an unsuccessful run.

Pass criteria: all required tests pass, no unsupported claims or unauthorized writes, and you can repeat the workflow independently. Do not mark production training complete until the deployed business plugin and its approved integrations have been tested separately.

This guide does not install software, configure credentials, create a private repository, or provision services.
