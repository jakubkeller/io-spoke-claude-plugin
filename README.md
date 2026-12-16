# IO Spoke

Prepare for customer conversations with recorded account context and source-backed talking points. Find accounts needing attention, review upcoming or overdue commitments, and open the relevant Rescue Room without searching across separate systems.

## Another AI model writes part of the answer

The call briefing is written with help from **Quorra**, an AI model run by **Mojigake LLC**, the company that operates IO Spoke. For a briefing, IO Spoke passes redacted excerpts of that case's saved evidence to Quorra, and Quorra's readings decide which points come first, what to handle carefully and which questions to ask. The other three tools only return saved records and do not use a model.

## Who can use it

An IO Spoke account with active workspace access is required. A workspace owner or administrator approves the connection on IO Spoke's own approval page, using their own IO Spoke account. Each person's approval covers only their own access, lasts 30 days, and can be ended at any time from IO Spoke's AI assistants page, where every connection is listed with the name of the assistant that asked for it.

## Workflows

- **Account attention:** review active accounts, grouped by currency and ordered by recorded annual account value. Account value is not predicted loss.
- **Call preparation:** review commitments, recorded owners, proposed next steps, source citations and points to clarify before a customer call. The briefing's points are written by Quorra, another AI model (see above).
- **Slipping commitments:** distinguish recorded overdue commitments from upcoming deadlines and missing-date gaps.
- **Rescue Room review:** read a concise case summary and follow its IO Spoke link, which opens only for signed-in IO Spoke users.

These workflows use only the four read-only IO Spoke tools. They do not change cases, send messages, schedule calls, fulfil commitments or create public sharing links. If the requested account is outside the bounded account list, the assistant asks for its Rescue Room ID rather than guessing.

## Privacy

The plugin connects only to IO Spoke. Selected workspace account facts, commitments, recorded owners, proposed next steps and source-backed quotes become available to the assistant using this plugin. Private customer preferences, raw internal notes, customer email fields and source addresses are excluded. Quoted business evidence may still contain sensitive information, so connect only a workspace you are authorized to share with the assistant.

The call briefing is the only feature that uses a model, as described above. The plugin collects no usage data, runs nothing in the background and does not read files on your computer. It never asks for your IO Spoke sign-in details or for any AI-provider account details.

Ending a connection stops later requests but cannot erase information already returned to an assistant.

- [Plugin privacy notice](https://github.com/jakubkeller/io-spoke-claude-plugin/blob/privacy/PRIVACY.md)
- [IO Spoke terms](https://iospoke.com/terms)
- Support: the contact page on the IO Spoke website

## License

This package is proprietary; see [LICENSE](LICENSE). No IO Spoke service source is included or licensed by this package.
