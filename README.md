# IO Spoke

Prepare for customer conversations with recorded account context and source-backed talking points. Find accounts needing attention, review upcoming or overdue commitments, and open the relevant Rescue Room without searching across separate systems.

## Another AI model writes part of the answer

When you ask for a call briefing, IO Spoke sends redacted excerpts of that case's saved evidence to **Quorra**, an AI model run by **Mojigake LLC**, the company that operates IO Spoke. Quorra's readings write the briefing: which points come first, what to handle carefully and which questions to ask. The other three tools only return saved records and send nothing to a model.

## Install in Claude Code

```text
/plugin install io-spoke --marketplace jakubkeller/io-spoke-claude-plugin
```

This installs directly from the public source repository. It does not mean Anthropic has approved a directory listing. Installation alone does not authorize workspace access.

## Setup and platform support

An IO Spoke account with active workspace access is required. In IO Spoke, open Settings → AI assistants. An owner or administrator creates a read-only credential after reviewing the data-access disclosures. When this plugin asks for the credential, enter the `iomcp_` value without adding `Bearer`. Never paste it into a conversation, repository, issue, or support message.

This package currently uses Claude Code's sensitive `userConfig` input. It is validated for that configuration format; it is not a claim of verified installation or account access. Cowork does not prompt for a required option without a default. Do not advertise this credential flow as working across all Claude surfaces. A broader directory connector requires an approved authentication configuration, including OAuth or confirmed eligibility for Anthropic's limited fixed-header beta.

## Workflows

- **Account attention:** review active accounts, grouped by currency and ordered by recorded annual account value. Account value is not predicted loss.
- **Call preparation:** review commitments, recorded owners, proposed next steps, source citations and points to clarify before a customer call. The briefing's points are written by Quorra, another AI model (see above).
- **Slipping commitments:** distinguish recorded overdue commitments from upcoming deadlines and missing-date gaps.
- **Rescue Room review:** read a concise case summary and follow its authenticated IO Spoke link.

These workflows use only the four tools exposed by the IO Spoke MCP server. They do not change cases, send messages, schedule calls, fulfil commitments or create public sharing links. If the requested account is outside the bounded account list, provide its authenticated Rescue Room link rather than guessing its identity.

## Privacy and processing

The plugin itself connects only to `https://app.iospoke.com/api/mcp`. Selected workspace account facts, commitments, recorded owners, proposed next steps and source-backed quotes returned by the server become available to the assistant hosting this plugin. Private customer learning/preferences, raw internal notes, customer email fields and source URLs are excluded from these tool projections. Quoted business evidence may still contain sensitive information: grant access only to an assistant and organization you trust.

`brief_me` is the one tool that uses a model: IO Spoke sends minimized, redacted excerpts of saved evidence to Quorra, an AI model run by Mojigake LLC, and Quorra's readings write the briefing. This may incur processing costs. Listing tools or accounts does not call any model. The plugin contains no executable hooks, local server, telemetry or background job, and it does not inspect local files or environment credentials. The host stores the configured secret according to its sensitive-configuration mechanism; IO Spoke stores a hash for verification, not a recoverable copy.

A shared organization connector can expose the issuing account's workspace access to everyone enabled on that connector. Revocation stops later requests but cannot erase information already returned to an assistant. Credentials expire after 7 or 30 days. Revoke or replace them in IO Spoke Settings → AI assistants. Do not provide a normal IO Spoke login token or an AI-provider key.

Plugin privacy notice: [PRIVACY.md](PRIVACY.md)

Service terms: https://iospoke.com/terms

Support: support@iospoke.com

## Listing status and license

This is a source package prepared for review, not an approved marketplace listing or Anthropic endorsement. Marketplace publication, platform support and authentication eligibility require separate verification. This package is proprietary; see LICENSE. No IO Spoke backend or application source is included or licensed by this package.
