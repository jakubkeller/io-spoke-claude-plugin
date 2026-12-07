# IO Spoke Claude plugin privacy notice

Updated December 7, 2026. This notice covers the IO Spoke Claude plugin and its read-only MCP connection. IO Spoke is operated by Mojigake LLC. Contact support@iospoke.com for privacy questions or requests. This notice describes the plugin's current processing; it does not replace the IO Spoke service's applicable agreements or finalize the draft terms for the wider service.

## Information accessed and purpose

When you invoke a tool, IO Spoke checks the sign-in token, the person who allowed it, and that account's current workspace access. Tool inputs include an account's Rescue Room identifier and bounded filtering options. The plugin does not request your entire Claude conversation. IO Spoke uses these inputs to return authorized saved account information, recorded annual account values, commitments, owners, escalation summaries, proposed next steps and source-backed evidence for account review and call preparation. Names and personal information may occur in recorded business content or evidence quotes.

The tool projections exclude raw internal notes, private customer learning/preferences, customer email fields and source URL fields. Excluding these fields is not a guarantee that free-text business content contains no personal information. Only connect a workspace whose information you are authorized to share with the assistant.

## How access is given

The plugin's server, https://app.iospoke.com/api/mcp, uses the standard sign-in for MCP servers (OAuth 2.1 with a code challenge). The assistant registers itself with IO Spoke and sends the person to IO Spoke's approval page. A workspace owner or administrator signs in with their own IO Spoke account and chooses Allow or Decline. IO Spoke then returns the browser to the assistant's own address: claude.ai for Anthropic's hosted apps, or this computer for an app such as Claude Code that listens there.

IO Spoke issues a short-lived access token (one hour) and a renewal token, both stored by IO Spoke only as hashes. The renewal token is replaced each time it is used, and a replaced token presented again later ends the whole sign-in. A sign-in lasts 30 days. It authorizes the account of the person who allowed it and is not shared with other people.

## Who receives information

Returned information is sent to the Claude environment where you invoke the plugin, subject to that environment's access and retention settings.

The brief_me tool additionally sends minimized, redacted excerpts of saved evidence to Quorra, an AI model run by Mojigake LLC (the company that operates IO Spoke), whose readings write the briefing's points and suggested questions. This may incur processing costs. Other tools do not call any model. The plugin's skills make no direct calls to separate services. Underlying hosting and AI processors support the IO Spoke service; this notice does not claim that their retention settings are identical to IO Spoke's. The wider service provider disclosures are available at https://iospoke.com/subprocessors and remain subject to the status stated there.

## Storage and retention

The MCP adapter does not save full Claude conversations or generated tool responses as conversation records. Existing workspace records and saved evidence remain stored by the underlying IO Spoke service; reading them does not delete them or create a new retention deadline.

Operational/security logs can include request method, sanitized URL path, network address and response status. The request logger does not intentionally record authorization headers or request/response bodies. Production application logs rotate by size (10 MB per file, three files), rather than a guaranteed elapsed-time deletion deadline. We therefore do not promise deletion of operational metadata within 30 days. The directory retention category is Longer. Assistant-host and AI-provider retention are separate; this notice does not promise zero retention by those services.

Connection and audit records support access control and security: IO Spoke records which person allowed which assistant, for which workspace, and when. A sign-in ending is not a promise that related records are deleted at the same time. The plugin has no local telemetry, executable hooks or background jobs and does not inspect local files or environment variables.

## Access, revocation and requests

The person who allowed a connection, or another workspace owner or administrator, can end it at any time in IO Spoke Settings → AI assistants, where every connection is listed. The assistant can also end its own sign-in. Sign-ins expire after 30 days. Revocation stops future authorized requests; it cannot erase data already returned to an assistant or its users.

For access, correction or deletion requests, contact support@iospoke.com without sending credentials or unnecessary customer information. Identity and workspace authority must be verified before action. This notice does not guarantee a deletion deadline, complete provider erasure or capabilities not yet implemented. The plugin is intended for adult business users, not users under 18.
