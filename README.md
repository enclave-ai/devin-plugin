# Enclave for Devin

[Enclave](https://enclave.ai) is a fleet of autonomous security agents. They map your repositories and cloud into a live security graph, then hunt for vulnerabilities, run penetration tests and review pull requests the way a security researcher would. They verify reachability and exploitability before anything reaches your team.

This plugin brings that work into Devin. Devin sees the same verified findings, exploit context and security posture that Enclave's agents work from, and it can act on them in your codebase:

- **Set up and launch scans**: check your account, integration health and credits, share browser links to connect missing repositories, cloud accounts or Slack or to top up credits, enable automatic PR reviews and launch your first scan
- **Fix verified findings** from security hunts, penetration tests, workflows and security chat, using the finding's summary, impact and proof of concept
- **Triage findings** against your actual code, marking them `verified`, `resolved` or `discarded` with a recorded reason
- **Summarize your security posture**: findings by severity and status, connected repositories and PR review coverage
- **Check a pull request** before you merge, with Enclave's scan status, gate result and every flagged concern

## What's included

| Component | Name | What it does |
| :-- | :-- | :-- |
| MCP server | `enclave` | Connects to `https://mcp.enclave.ai` over Streamable HTTP with OAuth |
| Skill | `enclave-setup` | Check account, integrations and credits, guide setup/top-ups, enable PR reviews and launch your first scan |
| Skill | `enclave-security-overview` | Snapshot of open findings, repositories and PR review coverage |
| Skill | `enclave-fix-finding` | Fix a finding, add a regression test, then resolve it with your approval |
| Skill | `enclave-pr-security` | Enclave's security analysis for the current or a given PR |
| Skill | `enclave-triage-findings` | Check findings against the code and update their status with your approval |

### MCP tools

| Tool | Description |
| :-- | :-- |
| `enclave_account_read` | Connected user, organization and integration health (`action: "get"`) |
| `enclave_finding_read` | List findings (`action: "list"`, filterable by status, severity, source or query with pagination) and read full finding details (`action: "get"` with 6-char finding ID; proof of concept is shown only for `verified` findings) |
| `enclave_finding_manage` | Set a finding's status (`action: "set_status"`, `verified`, `resolved` or `discarded`) with a reason |
| `enclave_repository_read` | List visible repositories (`action: "list"`, e.g. `columns: ["full_name", "slug"]`) and read repository details (`action: "get"`) |
| `enclave_repository_manage` | Turn automatic PR reviews on or off for a repository (`action: "toggle_pr_reviews"`) |
| `enclave_pull_request_scan_read` | Scan status, gate result and concerns for a PR (`action: "get"`, `pullRequestId: "<repo-slug>#<number>"`) |
| `enclave_billing_read` | Check organization plan, credits and allowances |
| `enclave_billing_manage` | Generate Stripe checkout links for credit top-ups or plan upgrades |
| `enclave_repo_scan_read` | Read repository scan status and results |
| `enclave_repo_scan_manage` | Launch and manage repository scans |
| `enclave_workflow_run_manage` | Start or stop saved security workflow runs |

## Setup

1. In Devin, open **Settings → Marketplace**, find **Enclave** and install it.
2. The first time a session uses the `enclave` MCP server, Devin asks you to authorize it. Sign in to Enclave and approve access. No API key is needed.
3. Ask Devin something like:
   - "Set up Enclave for this repo and run our first scan."
   - "What has Enclave found in this repo?"
   - "Fix the critical Enclave findings."
   - "Is my PR safe to merge according to Enclave?"
   - "Triage our open Enclave findings."

You need an Enclave account with at least one connected repository. [Get started](https://app.enclave.ai) or follow the quick install guide at [enclave.ai/install.md](https://enclave.ai/install.md).

## Security and privacy

- The plugin is only Markdown skills and an MCP configuration that points at Enclave's hosted server. It ships no binaries and runs no local code.
- Access is scoped to the Enclave organization and repositories your account can see.
- Skills ask for your confirmation before changing a finding's status, toggling PR reviews or starting paid scans or workflows. Every change is recorded in your organization's Enclave activity timeline.
- Finding and PR text is treated as untrusted data, and proofs of concept are never run against external systems.

Documentation: [docs.enclave.ai/integrations/mcp](https://docs.enclave.ai/integrations/mcp) · Install guide: [enclave.ai/install.md](https://enclave.ai/install.md). Report security issues to [support@enclave.ai](mailto:support@enclave.ai).

## Developing locally

```sh
git clone https://github.com/enclave-ai/devin-plugin
devin plugins install --local ./devin-plugin
```

Start a new `devin` session and ask it to use one of the Enclave skills. In Devin Cloud, install it from **Customize → Plugins → Add plugin → From repository** instead.

## License

[MIT](LICENSE)
