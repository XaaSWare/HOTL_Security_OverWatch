<p align="left"><img src="assets/XaaSWare_HOTL_Black.png" alt="XaaSWare · Human on the Loop" width="300"></p>

# HOTL Security OverWatch
© 2026 XaaSWare™ All Rights Reserved. XaaSWare, Inc. :: One World Trade Center Suite 8500 New York, New York 10007 :: 844.247.XaaS Antonio Gutierrez (/ag) - CosmeCode

**XaaSWare Security Overwatch** is a Human-on-the-Loop (HOTL) AI security skill. It runs the whole security apparatus, from threat intel to incident response, as one loop. CosmeCode does the watching, scanning, testing and paperwork. A human approves every step that can't be undone.

## The loop

```
SCOPE → 1 Threat Intel → 2 Scan Code & Deps → 3 Red-Team AI → 4 Secrets & Access → 5 Comply & Audit → 6 Respond
              ↑                                                                                          │
              └──────────────────────── lessons, new IOCs, regressions ──────────────────────────────────┘
```

| Stage | What it does | Preferred tools (fallbacks built in) |
|---|---|---|
| 1 Threat Intel | Pulls live CVEs and advisories and repo security alerts, then builds a threat model (STRIDE plus the OWASP Top 10 for LLM Applications) | Web search, GitHub, threat model |
| 2 Scan Code & Deps | Runs SAST, SCA, IaC, container and AI supply-chain scans (MCP servers, skills, agent prompts, SBOM), checks reachability and deduplicates findings | Snyk, Semgrep, `/security-review` |
| 3 Red-Team AI | Tests for prompt injection, jailbreaks, data leakage and tool abuse, on authorized targets only and from a written plan | promptfoo, garak |
| 4 Secrets & Access | Sweeps for leaked secrets, reviews access against least privilege, and drafts a rotation plan ordered by blast radius | Vault Radar, Vault |
| 5 Comply & Audit | Maps findings to SOC 2, ISO 27001, NIST AI RMF and EU AI Act controls and builds an evidence pack | Drata, Vanta |
| 6 Respond | Triages severity and drafts alerts, tickets and a living incident runbook | Slack, Jira, Sentry |

At the start of each run, the skill checks which tools are connected. If one is missing, it switches to a fallback method and never claims the tool ran.

## Human-on-the-Loop gates

Nothing in this list happens without an explicit **YES** from the human owner:

- rotating, revoking or deleting secrets
- changing IAM roles, policies or permissions
- probing or attacking live systems
- posting alerts or paging on-call
- creating, moving or closing tickets
- opening or merging PRs
- submitting evidence to an auditor or compliance platform
- sending anything to a customer or regulator

Red-team work runs only on systems with written authorization on record. Secret values are never printed. Every finding cites its source.

## Outputs

- **Findings Report**: overall posture, the top three actions, and ranked findings, each with evidence, a fix, an owner and how the fix will be verified.
- **Audit Evidence Pack**: a control index, timestamped and hashed evidence, and an approvals log.
- **Incident Runbook**: detect, triage, contain, eradicate, recover, communicate, and post-incident lessons.

## Install

- **Claude (claude.ai / desktop):** open Customize › Skills, choose Upload, and select `skills/xaasware-security-overwatch/SKILL.md`.
- **Claude Code:** copy `skills/xaasware-security-overwatch/` into `~/.claude/skills/` or into your project's `.claude/skills/`.

Then ask for a "security sweep", "overwatch on this repo", "red-team our agent", or "audit evidence for SOC 2".

## Repository

```
skills/xaasware-security-overwatch/SKILL.md   the skill
docs/overview.html                            branded one-page overview (download it and open it in a browser)
assets/XaaSWare_HOTL_Black.png / _White.png   XaaSWare HOTL logo (v12-2026)
```

## License

Proprietary. All Rights Reserved. You may read this repository, but you may not copy, modify, distribute or use it without the written permission of XaaSWare, Inc. See [LICENSE](LICENSE). Permission requests: HOTL@XaaSWare.io or 844.247.XaaS. XaaSWare™, CosmeCode and the XaaSWare logo are trademarks of XaaSWare, Inc.

## Intent-as-Code

[.xaasware/intent.yaml](.xaasware/intent.yaml) states this repo's intended security posture and what its agents may do, must ask a YES for, and must never do. Each Repo Report checks the repo against it and reports drift.

---
© 2026 XaaSWare™ All Rights Reserved. XaaSWare, Inc. :: One World Trade Center Suite 8500 New York, New York 10007 :: 844.247.XaaS Antonio Gutierrez (/ag) - CosmeCode
