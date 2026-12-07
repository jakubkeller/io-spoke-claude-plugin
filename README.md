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

An IO Spoke account with active workspace access is required. There is nothing to paste and no key to create.

The first time Claude uses an IO Spoke tool, it opens IO Spoke's approval page in your browser. Sign in with your own IO Spoke account, check which assistant is asking and for which workspace, and choose **Allow**. Only a workspace owner or administrator can allow it.

Access lasts 30 days, after which the assistant asks again. End it at any time in IO Spoke under Settings → AI assistants, where every connection is listed with the name of the assistant that asked for it.

This is the standard sign-in for MCP servers (OAuth 2.1 with a code challenge): the assistant registers itself, IO Spoke shows you the request, and the assistant receives a short-lived access token that it renews. Each person signs in with their own account, so a connection never carries one person's access to everyone who uses the assistant. It was verified with Claude Code and with the official MCP client toolkit. Assistants that cannot open a browser can still use a read-only credential created in IO Spoke under Settings → AI assistants.

## Workflows

- **Account attention:** review active accounts, grouped by currency and ordered by recorded annual account value. Account value is not predicted loss.
- **Call preparation:** review commitments, recorded owners, proposed next steps, source citations and points to clarify before a customer call. The briefing's points are written by Quorra, another AI model (see above).
- **Slipping commitments:** distinguish recorded overdue commitments from upcoming deadlines and missing-date gaps.
- **Rescue Room review:** read a concise case summary and follow its authenticated IO Spoke link.

These workflows use only the four tools exposed by the IO Spoke MCP server. They do not change cases, send messages, schedule calls, fulfil commitments or create public sharing links. If the requested account is outside the bounded account list, provide its authenticated Rescue Room link rather than guessing its identity.

## Privacy and processing

The plugin itself connects only to `https://app.iospoke.com/api/mcp`. Selected workspace account facts, commitments, recorded owners, proposed next steps and source-backed quotes returned by the server become available to the assistant hosting this plugin. Private customer learning/preferences, raw internal notes, customer email fields and source URLs are excluded from these tool projections. Quoted business evidence may still contain sensitive information: grant access only to an assistant and organization you trust.

`brief_me` is the one tool that uses a model: IO Spoke sends minimized, redacted excerpts of saved evidence to Quorra, an AI model run by Mojigake LLC, and Quorra's readings write the briefing. This may incur processing costs. Listing tools or accounts does not call any model. The plugin contains no executable hooks, local server, telemetry or background job, and it does not inspect local files or environment credentials. IO Spoke stores a hash of each sign-in token for verification, not a recoverable copy, and records which person allowed which assistant and when.

A sign-in belongs to the person who allowed it. Revoking it stops later requests but cannot erase information already returned to an assistant. Sign-ins last 30 days. Revoke them in IO Spoke Settings → AI assistants. The plugin never asks for an IO Spoke password, a sign-in token or an AI-provider key.

Plugin privacy notice: [PRIVACY.md](PRIVACY.md)

Service terms: https://iospoke.com/terms

Support: support@iospoke.com

## Listing status and license

This is a source package prepared for review, not an approved marketplace listing or Anthropic endorsement. Marketplace publication, platform support and authentication eligibility require separate verification. This package is proprietary; see LICENSE. No IO Spoke backend or application source is included or licensed by this package.
